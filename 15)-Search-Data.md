Once the raw property data is loaded we can create additional tables that we'll need for our client app.  We'll start with a list of locations based on the municipalities from our source data.
```
cockroach sql --url "$conn_str" -e """
CREATE TABLE property_location AS
SELECT DISTINCT
    property_data->'countyData'->>'COUNTY_NAME' AS county_name,
    property_data->'countyData'->>'DISTRICT_NAME' AS district_name,
    property_data->'countyData'->>'Municipality' AS municipality
FROM raw_property_data
WHERE property_data->'countyData' IS NOT NULL;
"""
```

And for property ratings:
```
cockroach sql --url "$conn_str" -e """
CREATE TABLE property_rating (
    id INT PRIMARY KEY,
    description STRING
);

INSERT INTO property_rating (id, description)
VALUES
    (12, 'Low Quality Dwelling'),
    (13, 'Fair Quality Dwelling'),
    (14, 'Below Average Quality Dwelling'),
    (15, 'Average Quality Dwelling'),
    (16, 'Standard Quality Dwelling'),
    (17, 'Above Standard Quality Dwelling'),
    (18, 'Good Quality Dwelling'),
    (19, 'High Quality Dwelling'),
    (20, 'Superior Quality Dwellings');
"""
```

And we'll create an index and foreign key relationship on our vector table:
```
cockroach sql --url "$conn_str" -e """
CREATE INDEX ON property_vectors (municipality);

DELETE FROM property_vectors
WHERE id IN (
	SELECT v.id
	FROM property_vectors v
	LEFT OUTER JOIN raw_property_data r ON r.id = v.id
	WHERE r.id IS NULL
);

ALTER TABLE property_vectors ADD CONSTRAINT data_fk FOREIGN KEY (id) REFERENCES raw_property_data (id) ON DELETE CASCADE;
"""
```

Open a separate system terminal to run the property search application, don't forget to also load the virtual environment.  First we need to store the connection string to our vector database as an environment variable.  Then launch app and test the interface with vector search.
```
conda activate tf-macos
export DATABASE_URL="postgresql://root@localhost:26257/defaultdb?sslmode=disable"
python property_search.py
```

[<Back](https://github.com/roachlong/sample-similarity-search/wiki/14\)-Model-Training) <div align="right">[Next>](https://github.com/roachlong/sample-similarity-search/wiki/Home)</div>