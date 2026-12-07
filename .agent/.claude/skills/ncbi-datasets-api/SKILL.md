---
name: ncbi-datasets-api
description: "Verify public NCBI assembly accession, organism and taxonomy metadata used in FHR specification examples."
---

# Verify FHR example assembly metadata

Start with the precise accession written in the FHR example and the example's source receipt. Record whether it uses RefSeq (`GCF_`) or GenBank (`GCA_`), including the version suffix. Check that a substituted value has an assembly accession's prefix, digits and version before making a request.

Use public metadata from [NCBI Datasets](https://www.ncbi.nlm.nih.gov/datasets/docs/v2/api/rest-api/) or the locally installed [Datasets CLI](https://www.ncbi.nlm.nih.gov/datasets/docs/v2/reference-docs/command-line/datasets/summary/genome/).

```sh
datasets summary genome accession "$ACCESSION" --as-json-lines
# Public metadata API alternative
curl --fail --silent --show-error --max-time 20 \
  "https://api.ncbi.nlm.nih.gov/datasets/v2/genome/accession/$ACCESSION/dataset_report"
```

Record the returned accession and version, organism scientific name and NCBI tax ID. Capture relevant assembly name, assembly level, RefSeq/GenBank source and any paired-assembly or replacement information separately. If you need to reconcile a taxonomic synonym, verify it against the NCBI taxonomy record for the reported ID and retain both observed values. Check response shape, status and record count. A replacement or paired accession is distinct evidence and cannot silently substitute for the cited version.

Compare the observations with the example, the archived fixture identity and applicable source receipt; cite the lookup URL and date. Public metadata cannot establish payload bytes, sequence masking or derivation. Use the existing `fair-bioheaders` skill and the repository's [example validator](../../../../scripts/validate_examples.py) when header validation is in scope. Retain example and contract bytes during the audit.

Return the example path, expected and observed accession, organism and tax ID, endpoint and date, and a verified, mismatch or unverified verdict with the smallest next check. This workflow uses metadata only.

## Attribution

Based on the workflow in [Wentor AI](https://github.com/wentorai/research-plugins), identified in the [source snapshot](https://github.com/molikd/Auto-Empirical-Research-Skills/blob/13131594972d767e25a9d5bc716be76742206beb/skills/43-wentorai-research-plugins/skills/domains/biomedical/ncbi-datasets-api/SKILL.md) (SHA-256 `fcb65908ea40243e513f2f53c2fa821055f4623a1653e41b422d47eab29a9436`). Adapted for the repository; see the [upstream MIT terms](LICENSE.upstream).
