To create the change feed in cockroachdb you'll need the connection string to your database, as well as an organization with a temporary license, which we'll provide for the demo.  We'll store this information as variables in the system shell window.  On Mac variables are assigned like ```my_var="example"``` and on Windows we proceed the variable assignment with a $ symbol ```$my_var="example"```.
```
conn_str="postgresql://localhost:26257/defaultdb?sslmode=disable"
organization="Workshop"
license="willBeProvided"
```
Next we can configure our cluster to enable CDC using the variables provided above.
```
cockroach sql --url "$conn_str" -e """
SET CLUSTER SETTING cluster.organization = '$organization';
SET CLUSTER SETTING enterprise.license = '$license';
SET CLUSTER SETTING kv.rangefeed.enabled = true;
"""
```

[<Back](https://github.com/roachlong/sample-similarity-search/wiki/09\)-Cockroach) <div align="right">[Next>](https://github.com/roachlong/sample-similarity-search/wiki/11\)-Schema-Objects)</div>