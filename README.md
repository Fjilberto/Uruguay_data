# SNP Genotypes for reference samples and studied locations (Rio de la Plata, South of Chile, Magallanes, Tierra del Fuego and Falkland Islands)

# This repository also includes the complete per-individual probability outputs per-individual from each used method.

Reference samples:

Species Code Location Country N° Individuals 

*M. chilensis* Mch Chiloé Chile 29 

*M. edulis* Me_AM Indian River, Delaware USA 26 

*M. edulis* Me_EU Lough Foyle North Ireland 28 

*M. galloprovincialis* Mg_Med Oristano Italy 29 

*M. galloprovincialis* Mg_Atl Camarinal Spain 28 

*M. planulatus* Mpl Akaroa South Island New Zealand 30 

*M. platensis* Mp Comodoro Rivadavia Argentina 35 

*M. trossulus* Mt Halifax Canada 28 


Samples from Rio de la Plata, South of Chile, Magallanes, Tierra del Fuego and Falkland Islands:

Code 	Location 	Country 	Year 	Latitude/Longitude 	n

PBUY 	Playa del Barco 	Uruguay 	2018 	-34,595/-54,1235 	4 

LPUY 	La Paloma 	Uruguay 	2018 	-34,6700/-54,1600 	29 

PEUY 	Puerto del Este 	Uruguay 	2018 	-34,961/-54,9554 	24 

PRUY 	Piriápolis 	Uruguay 	2016 	-34,8819/-55,2855 	20 

BSAR# 	Buenos Aires 	Argentina 	2012 	-36,5700/-56,6800 	30 

MPAR# 	Mar del Plata 	Argentina 	2014 	-37,9427/-57,5900 	30 

BBAR# 	Bahia Blanca 	Argentina 	2012 	-38,9700/-60,5500 	36 

CTCL 	Chaitén 	Chile 	2019 	-42,9120/-72,7187 	27 

RMCL 	Raúl Marín Balmaceda 	Chile 	2019 	-43,7691/-72,9512 	23 

PCCL 	Puerto Cisnes 	Chile 	2019 	-44,7247/-72,6886 	20 

IPCL 	Isla Peel 	Chile 	2014 	-50,8416/-74,0115 	29 

FKUK* 	Falkland Island 	United Kingdom 	2015 	-51,8266/-58,9722 	20 

BACL* 	Bahía Azul 	Chile 	2019 	-52,4941/-69,522 	21 

PMAR* 	Punta María 	Argentina 	2018 	-53,9469/-67,482 	20 

SGCL* 	San Gregorio 	Chile 	2019 	-52,5677/-70,0759 	20 

BLCL* 	Bahia Laredo 	Chile 	2019 	-52,9694/-70,8255 	20 

PACL* 	Punta Arenas 	Chile 	2018 	-53,1651/-70,9008 	20 

PPCL 	Puerto Percy 	Chile 	2017 	-52,8898/-70,1226 	13 

BICL* 	Bahia Inútil 	Chile 	2016 	-53,4727/-69,3038 	19 

CMCL* 	Caleta Maria 	Chile 	2016 	-54,4812/-68,9934 	17 

CAAR* 	Cruce Almanza 	Argentina 	2018 	-54,8539/-67,5033 	27 

ALAR* 	Almanza 	Argentina 	2018 	-54,8689/-67,5523 	19 

PNCL 	Puerto Navarino 	Chile 	2020 	-54,9249/-68,3245 	20 

PWCL 	Puerto Williams 	Chile 	2020 	-54,9340/-67,6146 	28

#: Locations analyze previously by Zbawicka et al., 2018. * Locations analyze with more individuals by Jilberto et al., 2024. 

## Repository Structure

```text
Uruguay_data
.
├── README.md
├── genotypes/
│   └── uruprocesado80v2.gen
├── six_reference_species/
│   └── geneclass6r
├── three_reference_species/
│   ├── dapc3r
│   ├── geneclass3r
│   └── structure3r
└── two_reference_species/
    ├── dapc2r
    ├── geneclass2r
    ├── newhybrids2r
    └── structure2r
