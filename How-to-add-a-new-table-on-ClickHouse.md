## First time login
_Skip this part if you already have access to PyTorch Dev Infra ClickHouse cluster on https://console.clickhouse.cloud_

For metamates, goto https://console.clickhouse.cloud and login with your Meta email. The portal uses SSO, so you just need to follow the step on your browser to request access.

For external partners, please create an issue on https://github.com/pytorch/test-infra with your reason on why you need that access. Once the issue is created, cc @clee2000 and @huydhn so that we can review your use cases.

We grant read-only access by default.

## Prepare the schema and create the table

The first thing to do is to take a look at https://clickhouse.com/docs/en/sql-reference/statements/create/table to get familiar with CH SQL syntax.  Note that there are several available databases on our cluster, some of the most important ones are:

* The `default` database that includes all GitHub events.
* The `benchmark` database for all benchmark and metrics data.

If you need a new database, please reach out to @clee2000. All ClickHouse tables are backed by either DynamoDB for mutable records like GitHub events or S3 for immutable records like logs.

1. Write down your `CREATE TABLE` query and submit it for review, i.e. https://github.com/pytorch/test-infra/pull/5839.  Once it's approved, you can