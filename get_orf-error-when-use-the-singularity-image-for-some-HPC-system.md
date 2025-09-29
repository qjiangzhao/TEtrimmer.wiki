### TEtrimmer `getorf` Error (Error code 1)

## Error Log Example
When running TEtrimmer inside **Singularity** on some HPC systems, you may encounter errors like:

getorf failed for rnd_1_family_470.fasta with error code 1

/usr/bin/which: unrecognized option '--tty-only'
BusyBox v1.36.1 (2024-06-02 11:42:27 UTC) multi-call binary.

Error: File /../share/EMBOSS/acd/getorf.acd line 0: ACD file not opened

## Cause

This error is due to **EMBOSS `getorf`** not being able to find its **ACD (Application Command Definition)** and **data files** inside the container.  

- On some systems (e.g., ACCESS Anvil), the host environment injects BusyBox `which` and overrides paths, so EMBOSS cannot locate:
  - `getorf.acd` (the command definition file)
  - `EMBOSS data` directory (used for translations and codon tables)

- On other systems (e.g., RWTH Aachen HPC), the environment is cleaner, so the issue does not appear.


## Solution

You must explicitly set the EMBOSS environment variables when running TEtrimmer with Singularity:

```bash
singularity exec --cleanenv --writable-tmpfs \
  --env EMBOSS_ACDROOT=/opt/conda/share/EMBOSS/acd \
  --env EMBOSS_DATA=/opt/conda/share/EMBOSS/data \
  --bind /path/to/tetrimmer:/TEtrimmer_cloned \
  --bind /path/to/tests:/input \
  --bind /path/to/tests:/genome \
  --bind /path/to/tests:/output \
  --bind /path/to/pfam_database:/pfam \
  tetrimmer_1.5.4--hdfd78af_0.sif \
  python /TEtrimmer_cloned/TEtrimmer.py \
  -i /input/test_input.fa \
  -g /genome/test_genome.fa \
  -o /output \
  --pfam_dir /pfam \
  -t 2 --classify_all --dedup
```

## Explanation

--cleanenv
Clears any conflicting environment variables from the host (e.g., BusyBox which).

--env EMBOSS_ACDROOT=/opt/conda/share/EMBOSS/acd
Tells EMBOSS where to find its ACD definitions. Without this, getorf cannot parse arguments.

--env EMBOSS_DATA=/opt/conda/share/EMBOSS/data
Points to the EMBOSS data files (e.g., codon tables).

--writable-tmpfs
Allows EMBOSS and BLAST to write temporary files inside the container in memory.