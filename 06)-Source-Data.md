We need to source data that we can publish through a data pipeline and eventually store in vectorized format.  I pulled some sample data from https://njpropertyrecords.com/ and then used a script to interface with their API to download property information as json files.

**Note** that you'll have to sign-up for their service.  Then go to their site and login.  Use developer tools from your browser to open the Network tab.  Select a request and copy the cookie data from the request headers.  Then store the cookies locally in a file under data/cookies.txt.

Then you can use the properties script to download information into the data folder.  For example, below will grab post-sale real estate information for five municipalities in Atlantic County.  There are 21 counties with 568 municipalities in NJ, but depending on your membership level you may be limited to how much you can download.
```
./properties.sh 0101 0105
```

[<Back](https://github.com/roachlong/sample-similarity-search/wiki/05\)-Register-your-Kernel) <div align="right">[Next>](https://github.com/roachlong/sample-similarity-search/wiki/07\)-Docker)</div>