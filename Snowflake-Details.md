### Overview

This is a list of help texts for connectors that officially support the `--assessment` flag.

Note that not all parameters are necessary and you should generally avoid using a parameter unless it is recommended by a guide or you have a very good understanding of how a given parameter is handled by the implementation.

The same list will be printed if you download the Dumper and run it with no arguments.

### `snowflake-lite` - Extracts data for the lite version of Snowflake assessment.

```
        --driver     The vendor-supplied driver JARs to use for this connector.
        --host       (default: localhost) The hostname of the database server. (Required if --url is not specified.)
        --user       The username for the database connection. (Required on most systems.)
        --password   The password for the database connection. (Required If not specified as an argument, will use a secure prompt..)
        --private-key-password Private Key file password. (Required If the private key file is encrypted..)
        --private-key-file Path to the Private Key file used for authentication. (Required If the database user uses keypair authentication..)
        --role       The Snowflake role to use for authorization.
        --warehouse  The Snowflake warehouse to use for processing metadata queries.
        --url        Overrides the generated JDBC URI for the database connection. (Required only for complex installations.)
```
### `snowflake-logs` - Dumps logs from Snowflake.
```
        --driver     The vendor-supplied driver JARs to use for this connector.
        --host       (default: localhost) The hostname of the database server. (Required if --url is not specified.)
        --user       The username for the database connection. (Required on most systems.)
        --password   The password for the database connection. (Required If not specified as an argument, will use a secure prompt..)
        --private-key-password Private Key file password. (Required If the private key file is encrypted..)
        --private-key-file Path to the Private Key file used for authentication. (Required If the database user uses keypair authentication..)
        --role       The Snowflake role to use for authorization.
        --warehouse  The Snowflake warehouse to use for processing metadata queries.
        --database   The name of the database to connect to for making queries.
        --url        Overrides the generated JDBC URI for the database connection. (Required only for complex installations.)
        --query-log-start Start date for query history to dump
        --query-log-days The number of days of query history to dump.
        --query-log-end End date for query history to dump
        -Dsnowflake.logs.query=value            Custom query for log dump.
        -Dsnowflake.logs.where=value            Custom where condition to append to query for log dump.
        -Dsnowflake.warehouse_events_history.query=value                Custom query for warehouse events history dump
        -Dsnowflake.automatic_clustering_history.query=value            Custom query for automatic clustering history dump
        -Dsnowflake.copy_history.query=value            Custom query for copy history dump
        -Dsnowflake.database_replication_usage_history.query=value              Custom query for database replication usage history dump
        -Dsnowflake.login_history.query=value           Custom query for login history dump
        -Dsnowflake.metering_daily_history.query=value          Custom query for metering daily history dump
        -Dsnowflake.pipe_usage_history.query=value              Custom query for pipe usage history dump
        -Dsnowflake.query_acceleration_history.query=value              Custom query for query acceleration history dump
        -Dsnowflake.replication_group_usage_history.query=value         Custom query for replication group usage history dump
        -Dsnowflake.serverless_task_history.query=value         Custom query for serverless task history dump
        -Dsnowflake.task_history.query=value            Custom query for task history dump
        -Dsnowflake.warehouse_load_history.query=value          Custom query for warehouse load history dump
        -Dsnowflake.warehouse_metering_history.query=value              Custom query for warehouse metering history dump
```
### `snowflake` - Dumps metadata from Snowflake.
```
        --driver     The vendor-supplied driver JARs to use for this connector.
        --host       (default: localhost) The hostname of the database server. (Required if --url is not specified.)
        --user       The username for the database connection. (Required on most systems.)
        --password   The password for the database connection. (Required If not specified as an argument, will use a secure prompt..)
        --private-key-password Private Key file password. (Required If the private key file is encrypted..)
        --private-key-file Path to the Private Key file used for authentication. (Required If the database user uses keypair authentication..)
        --role       The Snowflake role to use for authorization.
        --warehouse  The Snowflake warehouse to use for processing metadata queries.
        --database   The name of the database to connect to for making queries.
        --url        Overrides the generated JDBC URI for the database connection. (Required only for complex installations.)
        -Dsnowflake.metadata.databases.query=value              Custom query for databases dump.
        -Dsnowflake.metadata.databases.where=value              Custom where condition to append to query for databases dump.
        -Dsnowflake.metadata.schemata.query=value               Custom query for schemata dump.
        -Dsnowflake.metadata.schemata.where=value               Custom where condition to append to query for schemata dump.
        -Dsnowflake.metadata.tables.query=value         Custom query for tables dump.
        -Dsnowflake.metadata.tables.where=value         Custom where condition to append to query for tables dump.
        -Dsnowflake.metadata.externalTables.query=value         Custom query for externalTables dump.
        -Dsnowflake.metadata.externalTables.where=value         Custom where condition to append to query for externalTables dump.
        -Dsnowflake.metadata.columns.query=value                Custom query for columns dump.
        -Dsnowflake.metadata.columns.where=value                Custom where condition to append to query for columns dump.
        -Dsnowflake.metadata.views.query=value          Custom query for views dump.
        -Dsnowflake.metadata.views.where=value          Custom where condition to append to query for views dump.
        -Dsnowflake.metadata.functions.query=value              Custom query for functions dump.
        -Dsnowflake.metadata.functions.where=value              Custom where condition to append to query for functions dump.
        -Dsnowflake.metadata.storagemetrics.query=value         Custom query for table storage metrics dump.
        -Dsnowflake.metadata.storagemetrics.where=value         Custom where condition to append to query for table storage metrics dump.
```