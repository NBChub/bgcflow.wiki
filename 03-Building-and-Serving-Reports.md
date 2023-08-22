![Alt text](assets/03-Building-and-Serving-Reports.png "TITLE")

# Building a Markdown Report of the results
Once the snakemake job is finished, we can build a Documentation style report using MKDocs. The reports will be generated from several pipeline-specific Jupyter Notebooks, which is converted into Markdown report. 

The report can be generated using the command `bgcflow build report`.
The report will be located in `data/processed/<MY PROJECT>/docs/`.

Note that even if some of the jobs are not completed, you can still build a report for already finished jobs.

More about the `build` command:
```bash
$ bgcflow build --help
Usage: bgcflow build [OPTIONS] {report|database}

  Build Markdown report or use dbt to build DuckDB database.

  bgcflow build "report" will generate a Markdown report from the Jupyter
  notebook.

  bgcflow build "database" will use dbt to build a DuckDB database from the
  BGCFlow results.

Options:
  -n, --dryrun         Test run.
  -c, --cores INTEGER  Use at most N CPU cores/jobs in parallel. (DEFAULT: 8)
  --bgcflow_dir TEXT   Location of BGCFlow directory. (DEFAULT: Current
                       working directory.)
  -h, --help           Show this message and exit.
```

# Serving reports
Once the report has been completed, we can serve the MKDocs report using `bgcflow serve --project <PROJECT NAME>`, which by default will be served in http://localhost:8001. Running `bgcflow serve` will also list the available project names.

```bash
$ bgcflow serve
 - Use bgcflow serve --metabase to start a metabase server.

 - Use bgcflow serve --project <PROJECT_NAME> to serve a specific project report.
 - Available projects:
    - Lactobacillus_delbrueckii

 - Use bgcflow serve -h, --help for more information.
 ```

To serve the report from example project
```bash
bgcflow serve --project Lactobacillus_delbrueckii
```

![image](https://github.com/NBChub/bgcflow/assets/17520029/292e569b-102c-4fdf-896c-c1df55aa9595)
![image](https://github.com/NBChub/bgcflow/assets/17520029/d73bbb60-92bb-41fe-a0b9-561f88418f56)
![image](https://github.com/NBChub/bgcflow/assets/17520029/70559d5c-4dad-4162-ab3a-ae765471fe4e)
![image](https://github.com/NBChub/bgcflow/assets/17520029/44376352-fec4-4b4f-ae5f-206053e15bca)
![image](https://github.com/NBChub/bgcflow/assets/17520029/acf28078-aa00-4a9c-aadc-9bb7aa87018e)


