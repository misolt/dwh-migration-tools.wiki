## Metadata

This is an alternative to the basic extraction of `snowflake-lite`. The connector used is `snowflake`. Because the `snowflake` connector is not standalone, it needs to be combined with query logs to obtain all necessary data.

## Query Logs
Since we used the `snowflake` connector, time series data was not extracted. We need to run DWH Dumper again, which will extract the time series data together with query logs.

The connector to use for query logs and time series data is `snowflake-logs`. The command looks like this:

```
EXECUTABLE \
    --assessment \
    --connector snowflake-logs \
    --host HOST_NAME \
    --user USER_NAME \
    --role ROLE_NAME \
    --warehouse WAREHOUSE \
    --query-log-start STARTING_DATE \
    --query-log-end ENDING_DATE \
    --private-key-file PRIVATE_KEY_PATH \
    --private-key-password PRIVATE_KEY_PASSWORD
```
