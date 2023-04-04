# Circuit
A Circuit element in OpenDSS is...

## Creating a Circuit
An example of Circuit creation using OpenDSS syntax

`New "Circuit.CE_AL2-01" basekv=13.8 pu=1.000 bus1="883709" r1=0.00000 x1=0.00010`

## Mapping BDGD -> OpenDSS
|     OpenDSS    |     BDGD (CTMT)    |     Observações    |
|----------------|--------------------|--------------------|
|     Circuit    |     COD_ID         |     -              |
|     basekv     |     TEN_NOM        |     TTEN           |
|     pu         |     TEN_OPE        |     -              |
|     bus1       |     PAC_INI        |     -              |
|     r1         |     -              |     r1 = 0         |
|     x1         |     -              |     x1 = 0.0001    |

### TTEN table
|     COD_ID    |     TEN        |     DESCRIÇÃO        |
|---------------|----------------|----------------------|
|     0         |     0          |     Não informado    |
|     1         |     110        |     110 V            |
|     2         |     115        |     115 V            |
|     3         |     120        |     120 V            |
|     ...       |                |                      |
|     100       |     1000000    |     1000 kV          |
