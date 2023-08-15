![Alt text](assets/01-Setting-Project-Configurations.png "BGCFlow Wrapper")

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