There are three database objects we need to create for this sample workflow.
1. a database table to hold the raw property information as a json string
2. a changefeed to publish property data as it is loaded into the database
3. a database table to store the vectorized output from the data pipeline

For the raw property data we'll create the following table:
```
cockroach sql --url "$conn_str" -e """
CREATE TABLE raw_property_data (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    property_data JSONB,
    municipality STRING AS (property_data->'countyData'->>'Municipality') STORED,
    property_id STRING NOT NULL UNIQUE AS (property_data->>'id') STORED
);
"""
```

Then for the changefeed:
```
cockroach sql --url "$conn_str" -e """
CREATE CHANGEFEED
INTO 'kafka://localhost:9092?topic_name=property-updates'
WITH key_column = 'municipality', unordered
AS SELECT id, property_data, municipality
FROM raw_property_data
WHERE property_data->'countyData'->>'Property_Class' = '2';
"""
```

And for our vectorized input:
```
cockroach sql --url "$conn_str" -e """
CREATE TABLE property_vectors (
    id UUID PRIMARY KEY,
    municipality STRING NOT NULL,
    vector_data VECTOR(20),
    lat FLOAT8,
    lng FLOAT8,
    no_of_dwellings FLOAT8,
    corporate_owned BOOL,
    absentee FLOAT8,
    updated_at TIMESTAMP,
    sq_ft FLOAT8,
    building_class STRING,
    yr_built FLOAT8,
    taxrate FLOAT8,
    taxratio FLOAT8,
    rateyear FLOAT8,
    recorded_taxes FLOAT8,
    year_1 FLOAT8,
    land_assmnt_1 FLOAT8,
    building_assmnt_1 FLOAT8,
    total_assmnt_1 FLOAT8,
    sale_price FLOAT8
);
"""
```

[<Back](https://github.com/roachlong/sample-similarity-search/wiki/10\)-CDC-Configuration) <div align="right">[Next>](https://github.com/roachlong/sample-similarity-search/wiki/12\)-Consume-Data)</div>