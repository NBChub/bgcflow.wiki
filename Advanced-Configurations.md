# Configuring Rule Parameters
## Switching between antiSMASH version
From BGCFlow version `0.7.0`, user can switch between antiSMASH `6.1.1` and `7.0.0` by changing the `version` parameter in the global `config.yaml` file:
```yaml
rule_parameters:
  antismash:
    version: 7 # valid versions: 6, 7
```

## Using different GTDB releases
From BGCFlow version `0.7.0`, user can switch between GTDB releases by changing the parameter in the global `config.yaml` file:
```yaml
rule_parameters:
  install_gtdbtk:
    release: "214.1"
    release_version: "r214"
```
Check for valid release versions from https://data.gtdb.ecogenomic.org/releases/
The `release` and `release_version` refers to this examples:
 - release `214.1`, release_version `r214` --> https://data.gtdb.ecogenomic.org/releases/release214/214.1/auxillary_files/gtdbtk_r214_data.tar.gz
 - release `207`, release_version `r207_v2` --> https://data.gtdb.ecogenomic.org/releases/release207/207.0/auxillary_files/gtdbtk_r207_v2_data.tar.gz

## Using `ani_screen`in GTDB-tk
From BGCFlow version `0.7.0`, user can turn on GTDB-tk `ani_screen` by setting parameter in the global `config.yaml` file:
```yaml
rule_parameters:
  gtdbtk:
    ani_screen: TRUE
```