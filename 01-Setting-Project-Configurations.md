As many other Snakemake workflow, BGCFlow find information about the input and workflow setting inside the `config/` folder. This folder will have a `.yaml` file with the workflow configurations and metadata, which also points to the `samples` table containing the input paths.
# Using `bgcflow init` to get example configs
To load an example configuration, run this wrapper command:
```bash
bgcflow init
```
> **Note**: You should run this command inside the BGCFlow directory or use the arguments `--bgcflow_dir <my BGCFlow folder>`

More about the `init` command:
```bash
Usage: bgcflow init [OPTIONS]

  Create projects or initiate BGCFlow config from template. Use --project to
  create a new BGCFlow project.

  Usage: bgcflow init --> check current directory for existing config dir. If
  not found, generate from template. bgcflow init --project <TEXT> -->
  generate a new BGCFlow project in the config directory.

Options:
  --bgcflow_dir TEXT      Location of BGCFlow directory. (DEFAULT: Current
                          working directory)
  --project TEXT          Initiate a new BGCFlow project. Insert project name:
                          `bgcflow init --project <TEXT>`
  --use_project_pipeline  Generate pipeline selection template in PEP file
                          instead of using Global pipelines. Use with
                          `--project` option.
  --prokka_db TEXT        Path to custom reference file. Use with `--project`
                          option.
  --gtdb_tax TEXT         Path to custom taxonomy file. Use with `--project`
                          option.
  --samples_csv TEXT      Path to samples file. Use with `--project` option.
  -h, --help              Show this message and exit.
```
![Alt text](assets/01-Setting-Project-Configurations.png "BGCFlowWrapper")
# Global vs Project-specific Configuration
BGCFlow have two different configuration levels, global and project-specific. Both are defined as a `.yaml` format and structured like below:
```bash
config/
├── config.yaml # --> GLOBAL CONFIGURATION FILE
└── project_1
    ├── project_config.yaml # --> PROJECT CONFIGURATION FILE
    └── samples.csv
```

## Global configuration
The global configuration is defined in the `config.yaml` under the `config` folder. It's function is to:
- List projects that should be run in the main workflow and subworkflows
- Set up default pipelines/rules that will be run for all projects
- Locate the `resources` path
- Manage other settings that applies to all projects
## Project-specific configuration
Project specific configuration is a `.yaml` file defined in a `PEP` format, and can be put inside each project folder. It's function is to:
- Define a project id
- Give project description and metadata
- Locate the `samples` table containing a list of the inputs for each project
- Add additional information for the workflow run, such as custom `taxonomic assignment` or `custom reference gene annotation`
- Define pipelines/rules to run for a particular project. This will override and ignore the pipelines/rules defined in the global configuration.

### Step 2: Configure the workflow
Configure the workflow according to your needs by editing the files in the `config/` folder.

#### 2.1 Using template example
An example of the configuration files is provided in the `.examples` folder.

If you have a fresh copy of BGCFlow, you can initiate config and examples using by copying the necessary files to `config/` folder:
```shell
cp .examples/_config_example.yaml config/config.yaml
```

The above command will create a new file in `config/config.yaml`. You can adjust the `config.yaml` to configure your `project` and the workflow execution.

> **TIPS** - **`bgcflow_wrapper`** equivalent
>
> ```bash
> bgcflow init --bgcflow_dir bgcflow
> ```

#### 2.2 Configure your project
##### 2.2.1 PEP Format
As of BGCFlow version `>=0.4.0`, projects are now configured as a [Portable Encapsulated Project (PEP)](http://pep.databio.org/en/latest/). In the main `config/config.yaml`, each `project` starts with "`-`" and the variable `name` which points to a PEP config file.

```yaml
projects:
  - name: .examples/_pep_example/project_config.yaml
```
See [project_config.yaml](.examples/_pep_example/project_config.yaml) for an example of a PEP formatted project.

> **TIPS** - Initiate a project using **`bgcflow_wrapper`**:
>
> ```bash
> bgcflow init --project MY_PROJECT --bgcflow_dir bgcflow
> ```

##### 2.2.1 BGCFlow Format
A project can also be configured as previously described in BGCFlow version `<=0.3.3`. In the main `config/config.yaml`, each `project` starts with "`-`" and must contain the name of your project (`name`), the location of the sample file (`samples.csv`), and a rule configuration file (`project_config.csv`):

```yaml
projects:
  - name: example
    samples: .examples/_genome_project_example/samples.csv
    rules: .examples/_genome_project_example/project_config.yaml
```
Note that the location of the sample file and the rule configuration file is relative to your `bgcflow` directory.

Ideally, you can organize a project as a set of genomes from a certain clade (pangenome).

See [further configuration](#further-configuration) for more details.

#### 2.2 Setting Up Your Samples Information
The variable `sample_table` (PEP) or `samples` denote the location of your `.csv` file which specifies the genomes to analyze. Note that you can name the file anything as long as you define it in the `config.yaml`.

Example: `samples.csv`

| genome_id       | source | organism                        | genus        | species | strain     |closest_placement_reference|
|----------------:|-------:|--------------------------------:|-------------:|--------:| ----------:|--------------------------:|
| GCF_000359525.1 | ncbi   |                                 |              |         | J1074      |                           |
| 1223307.4       | patric | Streptomyces sp. PVA 94-07      | Streptomyces | sp.     | PVA 94-07  | GCF_000495755.1           |
| P8-2B-3.1       | custom | Streptomyces sp. P8-2B-3        | Streptomyces | sp.     | P8-2B-3    |                           |

Columns description:
- **`genome_id`** _[required]_:  The genome accession ids (with genome version for `ncbi` and `patric` genomes). For `custom` fasta file provided by users, it should refer to the fasta file names stored in the `data/raw/fasta/` directory with `.fna` extension. **Example:** genome id P8-2B-3.1 refers to the file `data/raw/fasta/P8-2B-3.1.fna`.
- **`source`** _[required]_: Source of the genome to be analyzed choose one of the following: `custom`, `ncbi`, `patric`. Where:
  - `custom`: for user-provided genomes (`.fna`) in the `data/raw/fasta` directory with genome ids as filenames
  - `ncbi`: for list of public genome accession IDs that will be downloaded from the NCBI refseq (GCF...) or genbank (GCA...) database
  - `patric`: for list of public genome accession IDs that will be downloaded from the PATRIC database
- `organism` _[optional]_: name of the organism that is the same as in the fasta header
- `genus` _[optional]_ : genus of the organism. Ideally identified with GTDBtk.
- `species` _[optional]_: species epithet (the second word in a species name) of the organism. Ideally identified with GTDBtk.
- `strain` _[optional]_ : strain id of the organism
- `closest_placement_reference` _[optional]_: if known, the closest NCBI genome to the organism. Ideally identified with GTDBtk.

Further formatting rules are defined in the `workflow/schemas/` folder.

#### 2.3 Rules: Choosing which analysis to run
In each projects, you can choose which analysis to run by setting the parameter value in the [`project_config.yaml`](.examples/_genome_project_example/project_config.yaml) to `TRUE` or `FALSE`:
```yaml
rules:
  bigscape: TRUE
  mlst: TRUE
  refseq_masher: TRUE
  seqfu: TRUE
  eggnog: FALSE
  ```
> **TIPS** - Finding available rules with **`bgcflow_wrapper`**
>
> ```bash
> bgcflow pipelines --bgcflow_dir bgcflow
> ```

> **TIPS** - Find out rule description with **`bgcflow_wrapper`**
>
> ```bash
> bgcflow pipelines --describe bigscape --bgcflow_dir bgcflow
> ```

See [List of Configurable Features](##List-of-Configurable-Features) for more details.