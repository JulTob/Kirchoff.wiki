#


```VHDL
biest Q+
S R
0 0 Q
0 1 1
1 0 0
1 1 X
=========
D
0 0
1 1
=======
J K
0 0 Q
0 1 0
1 0 1
1 1 Q
========
T
0 Q
1 Q
========
entity DETECTA is
port( CLK: in std_logic;
RST:
IN1:
OUT: out std_logic );
end DETECTA;
_____________

architecture MEALEYMOORE of DETECTA is
type ESTADO is (INIC, ST1, ST2);
signal NOW, NXT : ESTADO;
begin

SEQ: process(CLK,RST)
begin

if RST='1' then
NOW<=INIC;
elsif CLK'event and CLK='1' then
NXT<=NOW;
end if;
end process SEQ;


MACHN: process(NOW,IN1)
begin

case NOW is
when INIC =>
OUT<= (Moore)
if IN1='1'
NXT<=STX
OUT<= (Mealey)
else...
end case;
end process MACHN;


```