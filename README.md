# CloudFormation Nested Stack Template : Glue Catalog

<!-- Row 1: Status - Most Important -->
[![Release](https://img.shields.io/github/v/release/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-catalog?label=Release)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-catalog/releases)&nbsp;[![Release Workflow](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-catalog/actions/workflows/ci.yaml/badge.svg)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-catalog/actions/workflows/ci.yaml)&nbsp;[![Issues](https://img.shields.io/github/issues/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-catalog)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-catalog/issues)&nbsp;[![Last Commit](https://img.shields.io/github/last-commit/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-catalog)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-catalog/commits)

<!-- Row 2: Code Quality -->
[![Top Language](https://img.shields.io/badge/Languages-YAML-blue)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-catalog)&nbsp;[![Commits](https://img.shields.io/github/commit-activity/t/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-catalog)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-catalog/commits)

<!-- Row 3: Tech Stack -->
[![CloudFormation](https://img.shields.io/badge/CloudFormation-IaC-orange?logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudformation/)&nbsp;[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=anthropic&logoColor=white)](https://claude.ai/)

<!-- Row 4: Repository Info -->
[![Files](https://img.shields.io/github/directory-file-count/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-catalog)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-catalog)&nbsp;[![Repo Size](https://img.shields.io/github/repo-size/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-catalog)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-catalog)&nbsp;[![Release Date](https://img.shields.io/github/release-date/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-catalog)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-glue-catalog/releases)

<!-- Row 5: Custom Metrics -->
[![Custom Endpoint](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/bsubhamay/bd4a9a026c8d51396d69ffdbea657808/raw/cfn-nested-aws-glue-catalog.json)](https://gist.github.com/subhamay-bhattacharyya/bd4a9a026c8d51396d69ffdbea657808)

---

This repository contains a nested CloudFormation template that creates an AWS Glue Data Catalog table, with the database, table names, data format, data location and table columns driven by parameters. The database is created only for CI builds; other deployments point the table at an existing database.

## Overview

This is a **nested stack template** designed to be invoked from a parent/root CloudFormation stack. The template is stored in this repository and should be uploaded to an S3 bucket for reference by parent stacks.

## Template Files

- **`cloudformation/template.yaml`** — Nested template that creates a Glue database and an external Glue table
- **`cloudformation/parameters.json`** — Parameter values for the development environment
- **`cloudformation/stack-config.json`** — Stack name, template and parameter file paths used by the CI workflow (`.github/workflows/ci.yaml`)

## Template Features

- ✅ Glue Data Catalog database created only for CI builds (`CiSuffix` set), named from project, base name, environment and CI suffix
- ✅ Existing database selected with `DatabaseName` for all other deployments
- ✅ External Glue table with a configurable name and description
- ✅ Data format selection: PARQUET, CSV or JSON (sets the classification, input/output formats and SerDe)
- ✅ Optional S3 data location (omitted when left empty)
- ✅ Up to 10 table columns, each supplied as `name:type`
- ✅ CI suffix switches the template into CI mode (creates the database)

## Parameters

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `ProjectName` | String | — | Project name used as a prefix for the CI database name (required; lowercase letters, numbers, hyphens; max 20 characters) |
| `GlueCatalogBaseName` | String | `cfn-glue-catalog` | Base name for the CI database (lowercase letters, numbers, hyphens; max 40 characters) |
| `Environment` | String | `devl` | Deployment environment (`devl`, `test`, `prod`) used in the CI database name |
| `CiSuffix` | String | `""` | CI suffix. When set (CI build), the template creates the Glue database. When empty, the template uses `DatabaseName` instead |
| `DatabaseName` | String | — | Existing Glue database to create the table in (required, non-empty; lowercase letters, numbers, underscores). Used only when `CiSuffix` is empty; CI builds ignore it but still need a value |
| `DatabaseDescription` | String | `Glue Data Catalog database managed by CloudFormation` | Description of the database |
| `TableName` | String | `sample_table` | Table name (lowercase letters, numbers, underscores) |
| `TableDescription` | String | `Glue table managed by CloudFormation` | Description of the table |
| `DataFormat` | String | `PARQUET` | Data format of the table: `PARQUET`, `CSV` or `JSON` |
| `DataLocation` | String | `""` | Optional S3 URI of the table data, for example `s3://my-bucket/path/`. Leave empty to omit the location |
| `Column1` … `Column10` | String | `""` | Table column as `name:type`, for example `id:bigint`. Leave unused slots empty |

### Column Definitions

Each column is one parameter in the form `name:type`, for example:

```text
Column1 = id:bigint
Column2 = name:string
Column3 = created_at:timestamp
```

Fill the slots in order from `Column1`. Empty slots are left out of the table.

## Database Creation

The template creates a Glue database only for CI builds:

- **CI build (`CiSuffix` set):** the template creates `GlueDatabase` and the table is created in it.
- **Other deployments (`CiSuffix` empty):** no database is created. The table is created in the existing database named by `DatabaseName`.

The CI database name is built from the parameters with hyphens converted to underscores, because Glue database names allow only lowercase letters, numbers and underscores:

```text
{ProjectName}_{GlueCatalogBaseName}_{Environment}_{CiSuffix}
```

Example: `cfn_nested_cfn_glue_catalog_devl_12345`

## Outputs

- `GlueTableName` — Name of the Glue Data Catalog table (always returned)
- `GlueDatabaseName` — Name of the database created by the CI build (returned only when `CiSuffix` is set)

The outputs are not exported, so they are read from the nested stack's outputs, not with `Fn::ImportValue`.

## Usage

### 1. Upload the Template to S3

```bash
aws s3 cp cloudformation/template.yaml s3://your-cfn-bucket/templates/glue-catalog.yaml
```

### 2. Reference from a Parent Stack

In your parent/root CloudFormation template:

```yaml
GlueCatalogNestedStack:
  Type: AWS::CloudFormation::Stack
  Properties:
    TemplateURL: https://s3.amazonaws.com/your-cfn-bucket/templates/glue-catalog.yaml
    Parameters:
      ProjectName: !Ref ProjectName
      GlueCatalogBaseName: cfn-glue-catalog
      Environment: !Ref Environment
      CiSuffix: !Ref CiSuffix
      DatabaseName: my_existing_database
      TableName: sample_table
      DataFormat: PARQUET
      Column1: id:bigint
      Column2: name:string
    Tags:
      - Key: Environment
        Value: !Ref Environment

Outputs:
  GlueTableName:
    Value: !GetAtt GlueCatalogNestedStack.Outputs.GlueTableName
```

### 3. Deploy Using AWS CLI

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

This is a non-CI deployment, so `DatabaseName` must name a database that already exists. For a CI build, set `CiSuffix` and the template creates the database instead. Parameters left out keep their defaults.

## Best Practices Implemented

- ✅ Glue tables are created as external tables, so the data stays in S3
- ✅ Data format settings come from a single mapping, so the SerDe and formats always match the chosen format
- ✅ In CI builds the table references the created database with `Ref`, so the table is created after its database
- ✅ CI suffix gives each build a unique database
- ✅ Outputs return the table name, and the database name for CI builds

## License

MIT
