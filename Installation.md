## Git cloning

The repository can be cloned directly:

```
git clone https://github.com/sandberg-lab/NASC-seq.git
```

## Dependencies

The NASC-seq data processing pipeline requires the following software packages and libraries to be installed.

```
R 3.5.1
STAR (2.5.4b)
Samtools (1.9)
Python2.7 2.7.14
Python3 3.6.5
Java 1.8
Picard (MarkDuplicates 2.18.17-SNAPSHOT)
Cutadapt 1.18
fastQC 0.11.8
python3.6 devtools
PyStan 2.18.0.0 (python module)
Pandas 0.23.4 (python module)
Pysam 0.15.1 (python module)
joblib 0.13.0 (python module)
scipy xx.xx.xx (python module)
ggplot2 3.1.0 (R-package)
RsubRead 1.32.1 (R-package)
tidyr 0.8.2 (R-package)
dplyr 0.7.8 (R-package)
cowplot 0.9.3 (R-package)
```

For easy access, we provide an [[Amazon machine image (AMI)|NASC-seq Amazon Machine Image]] that has all dependencies as well as the NASC-seq pipeline pre-installed.