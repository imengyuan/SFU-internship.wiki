# F1_rep1: Filtering TPM in RSEM.isoforms.results


```
.
├── bowtie2.bam
├── bowtie2.bam.for_rsem.bam
├── bowtie2.bam.ok
├── filter_tpm.py
├── filter_tpm.py~
├── rep1.transcript-tpm.list
├── RSEM.genes.results
├── RSEM.isoforms.results
├── RSEM.isoforms.results.ok
├── RSEM.stat
│   ├── RSEM.cnt
│   ├── RSEM.model
│   └── RSEM.theta
├── transcript.TPM_larger_than_0.0.list
├── transcript.TPM_larger_than_10.0.list
├── transcript.TPM_larger_than_10.5.list
├── transcript.TPM_larger_than_1.0.list
├── transcript.TPM_larger_than_11.0.list
├── transcript.TPM_larger_than_11.5.list
├── transcript.TPM_larger_than_12.0.list
├── transcript.TPM_larger_than_13.0.list
├── transcript.TPM_larger_than_14.0.list
├── transcript.TPM_larger_than_15.0.list
├── transcript.TPM_larger_than_3.0.list
├── transcript.TPM_larger_than_4.5.list
├── transcript.TPM_larger_than_4.9.list
├── transcript.TPM_larger_than_5.0.list
├── transcript.TPM_larger_than_5.2.list
├── transcript.TPM_larger_than_5.5.list
├── transcript.TPM_larger_than_6.0.list
├── transcript.TPM_larger_than_8.0.list
└── transcript.TPM_larger_than_9.0.list

```



filter_tpm.py 
```python
import sys
f_in = open(sys.argv[1], "r")
value = float(sys.argv[2])
lines = f_in.readlines()

number_value = 0
total = 0
line_value = []

for line in lines:
    item = line.rstrip().split("\t")
    if item[0] == "transcript_id":
        continue
    else:
        tpm = float(item[1])
        total += 1
        if tpm > value:
            number_value += 1
            line_value.append(line)


f_in.close()
out_file = "transcript.TPM_larger_than_"+str(value)+".list"
f_out = open(out_file, "w")
for i in line_value:
    item = i.rstrip().split("\t")
    print(item[0], file=f_out)
f_out.close()

print("Number of total transcripts is ", total)
print("Number of transcripts with TPM > "+str(value)+" is ", number_value)
print("Check the result: "+out_file)

```