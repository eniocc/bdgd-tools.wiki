# Linecode
A Linecode element in OpenDSS is...

## Creating a Linecode
An example of Linecode creation using OpenDSS syntax

`New "Linecode.LT_2_1" nphases=1 basefreq=60 r1=4.650000 x1=3.560000 units=km normamps=520.0`

## Mapping BDGD -> OpenDSS
|     OpenDSS     |     BDGD (SEGCON)    |     Observações    |
|-----------------|----------------------|--------------------|
|     Linecode    |     COD_ID           |     -              |
|     nphases     |     -                |     1 a 4          |
|     basefreq    |     -                |     60             |
|     r1          |     R1               |     -              |
|     x1          |     X1               |     -              |
|     units       |     -                |     km             |
|     normamps    |     CMAX             |     -              |