# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a **CloudFormation template repository** that provides a reusable nested stack template for creating an AWS Glue Data Catalog table, with the database, table, data format, data location and columns all driven by parameters. The template is designed to be referenced by a parent CloudFormation stack via `TemplateURL`.

**Key characteristics:**

- One nested CloudFormation template: `cloudformation/template.yaml`
- Glue database created only for CI builds (`CiSuffix` set); other deployments use an existing database passed in as `DatabaseName`
- External Glue table with PARQUET, CSV or JSON format mappings
- Up to 10 table columns, each passed as `name:type`
- Outputs are not exported; parents read them with `!GetAtt`
- CI build runs through a reusable GitHub Actions workflow

## Project Structure

```text
cloudformation/
├── template.yaml                 # Nested template: Glue database (CI only) and external Glue table
├── parameters.json               # Parameter values used for the dev deployment
└── stack-config.json             # Stack name, template file and parameter file used by CI

.github/workflows/
├── ci.yaml                       # Loads stack-config.json and calls the reusable CI build workflow
├── claude.yaml                   # Claude GitHub workflow
├── claude-code-review.yaml       # Claude code review workflow
├── create-branch.yaml            # Auto-create feature branches from issues
├── notify.yaml                   # Notification workflow
└── setup-environments.yaml       # Environment setup workflow

.env/
└── environments.yaml             # Environment names (ci, devl) and regions (us-east-1)

.claude/                          # Claude Code project skills and settings
.devcontainer/devcontainer.json   # Dev container setup
README.md                         # Template documentation and usage examples
CHANGELOG.md                      # Generated changelog
```

## Development Commands

### Validate the template

```bash
cfn-lint cloudformation/template.yaml
aws cloudformation validate-template --template-body file://cloudformation/template.yaml --region us-east-1
```

`aws cloudformation validate-template` needs valid AWS credentials.

### Deploy a non-CI stack

`DatabaseName` must name a database that already exists, because the database is created only when `CiSuffix` is set.

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-nested-aws-glue-catalog-stack \
  --region us-east-1 \
  --parameter-overrides \
    DatabaseName=my_existing_database \
    TableName=sample_table \
    DataFormat=PARQUET \
    "Column1=id:bigint" \
    "Column2=name:string" \
    "Column3=created_at:timestamp"
```

`aws cloudformation deploy` does not read `cloudformation/parameters.json` directly, so pass the values as overrides as above. Parameters left out keep their defaults.

## Key Architecture Concepts

### Nested Stack Pattern

The template is referenced from a parent/root stack via `AWS::CloudFormation::Stack` and `TemplateURL`, pointing to S3.

- Nested template returns values through `Outputs`
- Outputs are **not** exported. Do not add `Export` blocks, because they create cross-stack dependencies that block stack updates and deletes.
- Parent reads outputs with `!GetAtt NestedStack.Outputs.OutputKey`

### Database Creation

- `HasCiSuffix` (`CiSuffix` non-empty) controls everything CI-specific.
- **CI build:** `GlueDatabase` is created, the table uses `!Ref GlueDatabase`, and `GlueDatabaseName` is returned.
- **Other deployments:** no database is created. The table uses `!Ref DatabaseName`, and `GlueDatabaseName` is not returned.

### Database Naming Convention

Glue database names allow only lowercase letters, numbers and underscores, so hyphens are converted to underscores:

```text
{ProjectName}_{GlueCatalogBaseName}_{Environment}_{CiSuffix}
```

Example: `cfn_nested_cfn_glue_catalog_devl_12345`

### Parameter-Driven Configuration

Key parameters:

- `ProjectName`, `GlueCatalogBaseName`, `Environment` (`devl`, `test`, `prod`): used only in the CI database name
- `CiSuffix`: CI mode switch and name suffix
- `DatabaseName`: existing database for non-CI deployments. Required and non-empty, even for CI builds, which ignore it. An empty value trips cfn-lint W1030 (`Ref` shorter than 1), which fails the CI lint step.
- `TableName`, `TableDescription`, `DatabaseDescription`
- `DataFormat`: `PARQUET`, `CSV` or `JSON`, mapped to classification, input/output formats and SerDe in `DataFormatMap`
- `DataLocation`: optional S3 URI; the `Location` property is omitted when empty
- `Column1` … `Column10`: `name:type` per slot; empty slots are left out

## Key Files to Understand

### `cloudformation/template.yaml`

**Purpose:** Creates a Glue Data Catalog table, and a database for CI builds.

**Resources:**

- `GlueDatabase` (`AWS::Glue::Database`): `Condition: HasCiSuffix`
- `GlueTable` (`AWS::Glue::Table`): external table, `DatabaseName` chosen by `HasCiSuffix`

**Outputs:**

- `GlueTableName`: always returned
- `GlueDatabaseName`: `Condition: HasCiSuffix`

**Metadata:** resources carry `com.aws.cloudformation.Context` metadata (`why`, `trust`, optional `must`). Keep it accurate when changing a resource. Use `trust: {src: infer, conf: low, note: "rationale not documented"}` when the rationale is not documented, rather than guessing. Allowed `trust.src` values are `authored`, `comment`, `commit` and `infer`.

### `cloudformation/stack-config.json`

Read by `ci.yaml` to find the stack name, template file and parameter file. Update it if those paths change.

### `.github/workflows/ci.yaml`

**Triggered on:**

- Manual `workflow_dispatch`
- Pushes to `main`, `feature/**` and `bug/**` that touch `cloudformation/**` or `ci.yaml`
- Pull requests to `main` that touch `cloudformation/**`

**Phases:**

1. **load-config:** reads `cloudformation/stack-config.json` and writes the values to the job summary
2. **ci-build:** calls the reusable workflow `subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf` with `environment: ci`
3. **generate-changelog** (main only): runs `orhun/git-cliff-action` and commits `CHANGELOG.md` with `[skip ci]`
4. **create-release** (main only): runs `subhamay-bhattacharyya-gha/create-release-action`

**Note:** `generate-changelog` expects a `cliff.toml`, which is not in the repository. Add it or the changelog step will fail.

## Testing & Validation

- Lint after every template change: `cfn-lint cloudformation/template.yaml`. It must exit 0.
- Check `parameters.json` is valid JSON: `python3 -m json.tool cloudformation/parameters.json`
- Deploy to a real account only when AWS credentials are available. Without them, `validate-template` and deploy fail with `InvalidClientTokenId`.

## Conventional Commits

Use conventional commit messages (`feat:`, `fix:`, `chore:`, `docs:`). The changelog is generated from commits by git-cliff, and the release job runs on `main`.

## When Modifying the Template

1. **Edit** `cloudformation/template.yaml`
2. **Update** `cloudformation/parameters.json` if you add, rename or remove a parameter
3. **Update** the parameter table and any usage examples in `README.md`
4. **Lint** with `cfn-lint cloudformation/template.yaml`
5. **Keep resource Metadata** (`com.aws.cloudformation.Context`) accurate for any resource you change
6. **Create a PR** with a conventional commit message
7. **Merge to main** to run the changelog and release jobs

## AWS Credentials & Environment

- `.env/environments.yaml` maps `ci` and `devl` to the `AWS-CFN-TEMPLATES` environment and lists `us-east-1` as the region.
- CI authenticates through AWS OIDC via the reusable workflow, which is passed `environment: ci`.
- The GitHub OIDC provider must trust the role the reusable workflow assumes.

## Current Branch

Main is the release branch. Feature work branches from main and merges back through a PR. Branch names follow `{type}/CFN-{issue-number}-{slug}` (for example `feature/CFN-42-add-glue-catalog`).
