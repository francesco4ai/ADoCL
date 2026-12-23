# ADoCL

**ADoCL: Anomaly-Aware Dynamic Concept Maintenance for Reliable Continual Learning**
Fabrizio Angiulli, Francesco De Luca, Fabio Fassetti (University of Calabria), SISAP 2026

> [!IMPORTANT]
> This repository is only a pointer. The official code is maintained by AIDALab at **[AIDALab-DIMES/ADoCL](https://github.com/AIDALab-DIMES/ADoCL)**.

[Code](https://github.com/AIDALab-DIMES/ADoCL) · [Paper](https://doi.org/10.1007/978-3-032-42224-8_16)

## About

ADoCL is a task-agnostic filter placed upstream of a continual learner. It processes a stream batch by batch, accepting data that belongs to the current or an emerging concept and holding back anomalous batches, without being misled by concept drift or task changes.

## Getting the code

```bash
git clone https://github.com/AIDALab-DIMES/ADoCL.git
```

See the [official README](https://github.com/AIDALab-DIMES/ADoCL#readme) for usage instructions. Please open issues and pull requests there.

## Citation

```bibtex
@InProceedings{10.1007/978-3-032-42224-8_16,
author="Angiulli, Fabrizio
and De Luca, Francesco
and Fassetti, Fabio",
editor="Schoeffmann, Klaus
and Carrara, Fabio
and Mic, Vladimir
and Connor, Richard
and Figueroa, Karina
and Dohnal, Vlastislav
and Sedmidubsky, Jan",
title="ADoCL: Anomaly-Aware Dynamic Concept Maintenance for Reliable Continual Learning",
booktitle="Similarity Search and Applications",
year="2027",
publisher="Springer Nature Switzerland",
address="Cham",
pages="198--213",
isbn="978-3-032-42224-8"
}
```
