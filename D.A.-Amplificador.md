# Modelo de Amplificador de Corriente

``` 
Fuente                 |  Amplificador Input
                 ——Ii——>
———(->)————————————————o——————|
|   is       |         +      |
|           [rs]       Vi    [Ri]
|            |         -      |
——————————————————————-o——————|


Amplificador Output     |  Carga
                  ——Io——>
———<{->}>———————————————o——————|
|   A_io·Ii   |         +      |
|            [ro]       Vo    [RL]
|             |         -      |
———————————————————————-o——————|

``` 

Ii = is · ( rs || Ri ) / Ri

Io = A_io · Ii · ( ro || RL) ) / RL

Ai = Io / Ii =  A_io · ( ro || RL ) / RL       
Ideal : Ai = A_io 
 

# Modelo de Amplificador de Transconductancia
``` 
Fuente                 |  Amplificador Input
                 ——Ii——>
———(-  +)————[rs]——————o——————|
|    Vs                +      |
|                      Vi    [Ri]
|                      -      |
——————————————————————-o——————|


Amplificador Output     |  Carga
                  ——Io——>
———<{->}>———————————————o——————|
|   G_mo·Vi   |         +      |
|            [ro]       Vo    [RL]
|             |         -      |
———————————————————————-o——————|

``` 

Vi = Vs · Ri / ( Ri + rs )

Vo = G_mo · Vi · ( ro || RL) )

Gm = G_mo · ( ro || RL )       
Ideal : G_mo = Gm 
 

# Modelo de Amplificador de Transimpedancia
``` 

Fuente                 |  Amplificador Input
                 ——Ii——>
———(->)————————————————o——————|
|   is       |         +      |
|           [rs]       Vi    [Ri]
|            |         -      |
——————————————————————-o——————|

Amplificador Output     |  Carga
                  ——Io——>
———<{-  +}>—————————————o——————|
|   Z_mo·Ii   |         +      |
|            [ro]       Vo    [RL]
|             |         -      |
———————————————————————-o——————|

``` 

Vi = Is · ( Ri || rs )

Vo = Z_mo · Ii · RL /( ro + RL )

Ii = Vi / rs

Zm = Vo / Ii = Z_mo · RL / ( ro + RL )        

 
