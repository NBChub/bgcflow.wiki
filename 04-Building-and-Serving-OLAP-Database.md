# Building Knowledgebase: ELT with DBT and DuckDB
![Alt text](assets/04-Building-and-Serving-OLAP-Database-00.png "TITLE")
BGCFlow integrates various bionformatic tools for the analysis of genomes and BGCs. Many of these tools generate table, or table-like outputs. Using `bgcflow build database` we can extract data from all this tables, build a parquet file, and load them into DuckDB (SQL OLAP Database) using data build tools (DBT).

This step will generate:
- Parquet tables, located in `data/processed/<PROJECT NAME>/data_warehouse/`
- DuckDB SQL database, located in `data/processed/<PROJECT NAME>/dbt/antiSMASH_<ANTISMASH_VERSION>/duckdb.db`

# Exploring the Knowledgebase with Metabase
## Metabase admin setup
![Alt text](assets/04-Building-and-Serving-OLAP-Database-01.png "TITLE")
For interactive exploration and visualization of the tables, BGCFlow utilizes Metabase, a popular business analytics platform.

To run metabase, run:
```bash
bgcflow serve --metabase
```

If you are running Metabase for the first time, you will be given a default admin id and password. Please change this once you access the admin panel of Metabase. Note that this password will only shown once!

```bash
$ bgcflow serve --metabase
(cd resources/metabase && java -Xms2g -Xmx8g -DMB_SETUP_TOKEN=ad0fb086-351b-4fa5-a17e-76282d2c9753 -jar metabase_v0.46.2.jar)
Metabase is running - pid: 20201
Connecting to metabase...
Retrying to connect: 1x
Retrying to connect: 2x
Retrying to connect: 3x
Metabase setup successful.

Login account: admin@bgcflow.com
Password: Q&@Gt853Q7Ae
Please change the password once you logged in.

Metabase is running at: http://localhost:3000
To add database connections, see: https://www.metabase.com/docs/latest/databases/connecting
Press q to quit Metabase server: 
```
This will start a Metabase server with DuckDB plugin that is served in http://localhost:3000. Follow the Metabase documentation to load and explore the data.

![image](https://github.com/NBChub/bgcflow/assets/17520029/09f105b8-ef66-4005-a724-d52201bd0d97)
![image](https://github.com/NBChub/bgcflow/assets/17520029/9c7b8c81-4220-44a8-af5e-cfeb9a6a4efe)
![image](https://github.com/NBChub/bgcflow/assets/17520029/4f04347b-10af-4567-9f96-247686c30896)
![image](https://github.com/NBChub/bgcflow/assets/17520029/e290a419-5c48-4568-8265-0eb85e60c3d0)
![image](https://github.com/NBChub/bgcflow/assets/17520029/ac335c7e-650d-41a6-becc-6ea326eba693)
![image](https://github.com/NBChub/bgcflow/assets/17520029/d84ca475-2831-44b0-bf21-a571c976dd90)
![image](https://github.com/NBChub/bgcflow/assets/17520029/d3c6dc92-f3f8-4818-b4bb-c51c9840307e)

