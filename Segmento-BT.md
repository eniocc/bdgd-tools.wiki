# LV Segment

## Creating a LV Segment

An example of LV Segment creation using OpenDSS syntax

New "Line.1002561885" phases=3 bus1="883709.1.2.3" bus2="1039850.1.2.3" linecode="T_36_3_3" length=0.044323 units=km

## Mapping BDGD -> OpenDSS
|     OpenDSS    |     BDGD (SSDBT)           |     Observações    |
|----------------|----------------------------|--------------------|
|     Line       |     LV_Segment + COD_ID    |     -              |
|     phases     |     FAS_CON                |     TFASCON        |
|     bus1       |     PAC_1                  |     -              |
|     bus2       |     PAC_2                  |     -              |
|     linecode   |     TIP_CND                |     -              |
|     length     |     COMP                   |     -              |
 
### TFASCON table
|     COD_ID    |     QUANT_FIOS    | FASES    |     DESCRIÇÃO                     |
|---------------|-------------------|----------|-----------------------------------|
|     0         |     0             |  0       |   Não informado                   |
|     ABCN      |     4             |  3       |   Conexão a 4 fios com 3 fases    |
|     ABC       |     3             |  3       |   Conexão a 3 fios com 3 fases    |
|     ABN       |     3             |  2       |   Conexão a 3 fios com 2 fases    |
|     ...       |                   |          |                                   |
|     N         |     1             |  0       |   fio sem fase                    |


