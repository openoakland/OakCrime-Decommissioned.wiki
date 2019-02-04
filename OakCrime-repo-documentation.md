# Supporting documentation for code in repository

## Loading initial data

* One simple way to load data into the database is using ~2500 [incidents from January'19](https://github.com/openoakland/OakCrime/blob/master/misc/oakcrime_190127.csv.zip).  this was produced by this `psql` command:

`\copy (select * from "dailyIncid_oakcrime" where extract(year from "cdateTime") > 2018) to 'oakcrime_190127.csv' with csv`

