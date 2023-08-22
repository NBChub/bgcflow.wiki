# Building Knowledgebase: ELT with DBT and DuckDB
![Alt text](assets/04-Building-and-Serving-OLAP-Database-00.png "TITLE")
BGCFlow integrates various bionformatic tools for the analysis of genomes and BGCs. Many of these tools generate table, or table-like outputs. Using `bgcflow build database` we can extract data from all this tables, build a parquet file, and load them into DuckDB (SQL OLAP Database) using data build tools (DBT).

This step will generate:
- Parquet tables, located in `data/processed/<PROJECT NAME>/data_warehouse/`
- DuckDB SQL database, located in `data/processed/<PROJECT NAME>/dbt_as_<ANTISMASH_VERSION>/duckdb.db`


<iframe src="https://drive.google.com/file/d/1_zUQALkE8viaVPghDZAAEXwy_Pb3SOMD/preview" width="640" height="480" allow="autoplay"></iframe>


# Exploring the Knowledgebase with Metabase
![Alt text](assets/04-Building-and-Serving-OLAP-Database-01.png "TITLE")
For interactive exploration and visualization of the tables, BGCFlow utilizes Metabase, a popular business analytics platform.

To run metabase, run:
```bash
bgcflow serve --metabase
```

This will start a Metabase server with DuckDB plugin that is served in http://localhost:3000. Follow the Metabase documentation to load and explore the data.