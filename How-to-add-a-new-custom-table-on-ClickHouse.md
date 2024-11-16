## First time login
_Skip this part if you already have access to PyTorch Dev Infra ClickHouse cluster on https://console.clickhouse.cloud_

For metamates, goto https://console.clickhouse.cloud and login with your Meta email. The portal uses SSO, so you just need to follow the step on your browser to request access. We grant read-only access by default.

## Prepare the schema and create the table

The first thing to do is to take a look at https://clickhouse.com/docs/en/sql-reference/statements/create/table to get familiar with CH SQL syntax.  Note that there are several available databases on our cluster, some of the most important ones are:

* The `default` database that includes all GitHub events.
* The `benchmark` database for all benchmark and metrics data.

If you need a new database, please reach out to us via https://fb.workplace.com/groups/4571909969591489 (for metamates) or create an issue and book an OH with us at https://github.com/pytorch/pytorch/wiki/Dev-Infra-Office-Hours (for external partners).

All ClickHouse tables are backed by either S3 for immutable records like metrics or DynamoDB for mutable records like GitHub events.  In both cases, you will need to:

1. Write down your `CREATE TABLE` query with the schema and submit it for review, i.e. https://github.com/pytorch/test-infra/pull/5839.  Once it's approved, you can create the table yourselves using CH cloud console if you have the necessary permission, or ping the reviewer to create it for you.
    1. An important note is that table backed by S3 requires a `_meta Tuple(bucket String, key String)` column, which is used later by the replicator to write the S3 path
2. For immutable records on S3, make sure that the workflow that uploads the data has the permission to do so. It usually means a 4-step process:
    1. Consults with PyTorch Dev Infra if you need a new S3 bucket and submit a PR to create one at https://github.com/pytorch-labs/pytorch-gha-infra/blob/main/runners/s3_bucket.tf if needed.
    2. Submit a PR to create a new OIDC role or edit an existing one to grant the write permission to the bucket, i.e. https://github.com/pytorch-labs/pytorch-gha-infra/pull/358.
    3. Use the new role in your workflow, i.e. https://github.com/pytorch/executorch/pull/2449, and start uploading to S3.
    4. Grant CH the permission to read from the bucket, i.e. https://github.com/pytorch-labs/pytorch-gha-infra/pull/536. This is optional if the bucket is public.
3. For mutable records on DynamoDB, a similar process applies but we will need to create a new DynamoDB table instead:
    1. Submit a PR to create a new DynamoDB table at https://github.com/pytorch-labs/pytorch-gha-infra/blob/main/runners/dynamo.tf, remember to enable streaming by setting `stream_enabled` to true.
    2. Submit a PR to create a new OIDC role with the permission to write to the table, i.e. https://github.com/pytorch-labs/pytorch-gha-infra/pull/422.
    3. Use the new role in your workflow, i.e. https://github.com/pytorch/pytorch/pull/129544, and start writing into DynamoDB.

## Update the replicator

After the records are available on S3 or DynamoDB, the next step will be to update the replicator lambdas to make the them available on the corresponding CH table. There are two replicators at the moment:

1. S3 replicator is at https://github.com/pytorch/test-infra/tree/main/aws/lambda/clickhouse-replicator-s3. Here is an example https://github.com/pytorch/test-infra/pull/5921, which defines a mapping from the S3 path to the corresponding CH table. S3 replicator, however, won't delete the records on CH because we assume that they are immutable.
2. Similarly, the DynamoDB replicator is at https://github.com/pytorch/test-infra/tree/main/aws/lambda/clickhouse-replicator-dynamo with a mapping from DynamoDB to CH table. This replicator handles all insert, update, and delete event from DynamoDB.

## Update the trigger

This part is not yet in Terraform, so this is currently done manually via our AWS Cloud console by going to the lambda / Configuration / Triggers.  Please reach out to the team if you need help here.