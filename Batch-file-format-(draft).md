## Template

A tabulate file without constraint on number of columns. A job per line. The first column must be the job type.
Each job parameter has a `key=value` syntax. Apart first column, order has no importance

### Align job

```
align	tool=<tool_id>	target=<target_url>	query=<query_url>	options=<options_id>
```
Mandatory:
- `tool`
- `target`

### Plot job

```
plot	map=<paf_url>	target=<target_url>	query=<query_url>
plot	backup="<backup_url>"
```

## Example

```
align	tool=minimap2	options=0-0	query=http://ftp.ensemblgenomes.org/pub/bacteria/release-52/fasta/bacteria_79_collection/escherichia_coli_str_k_12_substr_w3110_gca_000010245/dna/Escherichia_coli_str_k_12_substr_w3110_gca_000010245.ASM1024v1.dna_rm.toplevel.fa.gz	target=http://ftp.ensemblgenomes.org/pub/bacteria/release-52/fasta/bacteria_0_collection/escherichia_coli_str_k_12_substr_mg1655_gca_000005845/dna/Escherichia_coli_str_k_12_substr_mg1655_gca_000005845.ASM584v2.dna_rm.toplevel.fa.gz
align	tool=minimap2	options=0-0	query=http://ftp.ensemblgenomes.org/pub/bacteria/release-52/fasta/bacteria_22_collection/escherichia_coli_o157_h7_gca_004100305/dna/Escherichia_coli_o157_h7_gca_004100305.ASM410030v1.dna_rm.toplevel.fa.gz	target=http://ftp.ensemblgenomes.org/pub/bacteria/release-52/fasta/bacteria_0_collection/escherichia_coli_str_k_12_substr_mg1655_gca_000005845/dna/Escherichia_coli_str_k_12_substr_mg1655_gca_000005845.ASM584v2.dna_rm.toplevel.fa.gz
align	tool=minimap2	options=0-0	query=http://ftp.ensemblgenomes.org/pub/bacteria/release-52/fasta/bacteria_22_collection/escherichia_coli_o157_h7_gca_004100305/dna/Escherichia_coli_o157_h7_gca_004100305.ASM410030v1.dna_rm.toplevel.fa.gz	target=http://ftp.ensemblgenomes.org/pub/bacteria/release-52/fasta/bacteria_79_collection/escherichia_coli_str_k_12_substr_w3110_gca_000010245/dna/Escherichia_coli_str_k_12_substr_w3110_gca_000010245.ASM1024v1.dna_rm.toplevel.fa.gz
```