[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

# Energy Storage Systems in Spain

<img width="700" height="456" alt="image" src="https://github.com/user-attachments/assets/abdf2a95-2c28-4494-9baf-638eae731d0e" />


This repository provides a list of energy storage systems (ESS) currently providing services in Spain in 2026 in the form of a comma separated values (.csv) file.

The European Comission (EC) provides a map tool to visualize the ESS projects developed in Europe in [ses.jrc.ec.europa.eu/storage-inventory-maps](https://ses.jrc.ec.europa.eu/storage-inventory-maps). However, some useful information is missing such as references, ownership and technology used. Also some locations, names and information was either wrong or partially accurate. The aim of this repository is to provide this missing data and fix the inaccuracies I found during my research.

Columns of the file:
* ``WKT``: Multipoint in EPSG:3857. Use it to render the projects in a Geographic Information System (GIS) software.
* ``Name``: Name of the project.
* ``Status``: Whether the project is operative, projected or inactive.
* ``Technology``: Chemical (C), Electrochemical (EC), Mechanical (M), Pumped Hydropower Storage (PSH) or Thermal (T).
* ``SubTec``: Subtechnology
* ``Installed power (kW)``: Installed power in kW
* ``Duration (h)``: Capacity in hours
* ``Capacity (kWh)``: Capacity in kWh
* ``Ownership``: Owner of the ESS
* ``References``: References used to provide

Some information is still missing and denoted with ``N/D``.

## Authorship

* **Costa Dilmé, Sergi** (CITCEA-UPC): Main contributor

## Cite this

If used on your project, please provide a reference to this dataset as well as to the European Energy Storage Inventory Maps tool from the EC [ses.jrc.ec.europa.eu/storage-inventory-maps](https://ses.jrc.ec.europa.eu/storage-inventory-maps)

Use this citation format for such purpose (in review process, not yet available):

Costa Dilme, Sergi; Prieto Araujo, Eduardo; Gomis-Bellmunt, Oriol, 2026, "Energy Storage Systems in Spain", https://doi.org/10.34810/DATA4103, CORA.Repositori de Dades de Recerca

```
@data{DATA4103_2026,
author = {Costa Dilme, Sergi and Prieto Araujo, Eduardo and Gomis-Bellmunt, Oriol},
publisher = {CORA.Repositori de Dades de Recerca},
title = {{Energy Storage Systems in Spain}},
year = {2026},
doi = {10.34810/DATA4103},
url = {https://doi.org/10.34810/DATA4103}
}
```

