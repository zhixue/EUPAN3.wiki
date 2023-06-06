


### 2.1 ptpg
```
usage: eupan3.py ptpg [-h] -i <input.gff/gtf> [-r <str>] -o <output.gff/gtf>

optional arguments:
  -h, --help            show this help message and exit
  -i <input.gff/gtf>, --input <input.gff/gtf>
                        Path of input gff/gtf
  -r <str>, --region <str>
                        CDS or exon (default: CDS)
  -o <output.gff/gtf>, --output <output.gff/gtf>
                        Path of output gff/gtf
```

### 2.2 genecov
```
usage: eupan3.py genecov [-h] -a <input.gff/gtf> -b <input.bed> [-r <str>] -o
                         <output.cov> -n <str> [-m <int>]

optional arguments:
  -h, --help            show this help message and exit
  -a <input.gff/gtf>, --annotation <input.gff/gtf>
                        Path of input gff/gtf
  -b <input.bed>, --bed <input.bed>
                        bed of of coverage from bedtools
  -r <str>, --region <str>
                        CDS or exon (default: CDS)
  -o <output.cov>, --output <output.cov>
                        Path of output cov
  -n <str>, --sample_name <str>
                        Name of sample
  -m <int>, --min_depth <int>
                        Min depth (default: 1)
```

### 2.3 elecov
```
usage: eupan3.py elecov [-h] -a <anotation.bed> -b <input.bed> -o <output.cov> -n
                 <str> [-m <int>]

optional arguments:
  -h, --help            show this help message and exit
  -a <anotation.bed>, --annotation <anotation.bed>
                        Path of anotation.bed
  -b <input.bed>, --bed <input.bed>
                        bed of of coverage from bedtools
  -o <output.cov>, --output <output.cov>
                        Path of output cov
  -n <str>, --sample_name <str>
                        Name of sample
  -m <int>, --min_depth <int>
                        Min depth (default: 1)
```