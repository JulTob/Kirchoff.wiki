```VHDL
-{(-)\____
-{(+)/
Sin realim:
vcc+ si v(+)>v(-)
vcc- si v(+)<v(-)
Realim neg:
v(+)=v(-)
i-=ø=i+

====
Vin>>--z1--(-)---z2-|
Gr------(+) >>----Vout
Vout=(-z2/z1)*Vin

====
Vin>>(+)
Gr--[R(-)]--(-)--L[Rream]-->>Vout

Vout=(1+Rr/R_)Vin

=========

Diodos:
Ideal:
on=>Id>0
off=>Vd<0
Modelo1 o-D|-|·--o
Vdt=0.7
Modelo2 o-D|-|·--Rd-o
Modelor 3 Rd en par
Rd

iD=Is*e(VD/nuVt -1)

====
Transistor BJT
Ic= Beta*Ib
Ib=~Ic/beta
beta~100
=alfa/(1-alfa)
Vbe~0.7

Modelo1:
Bo--D|---oE
Co--<Ic=Beta*Ib>--oE
______
pequeña señal: vin (+Vin)
vin:C=>corto cc
Vin:C=>Abierto
pasan alternas (señal)
IB=Ib+ib
IC=beta(Ib+ib)
Cdesacople=>V

====
MOSFET D¬G->S

corte: Vgs<Vt=0.7
Vgs>Vt => Vgs-Vt=VL

Lin: VL>Vds
Id=Kn[2*VL*Vds-vds^2]
Kn=k W /2L Wide Length Channel

Saturado:Vds>VL
Id=k* VL^2

Modelo1:
ohm/li:
Do--R[1/kVL]---oS
Go--|+ Vgs -|--oS
Sat
Do--(Id=K*VL^2 /2 ->)---oS
Go--|+ Vgs -|--oS

______
Pequeña señal
vpp<<2VL
id=vs*2KnVL=vs*Id'
___
pnp =>Vsg

suposiciones

====
Filtros

LowPass
H=K 1/(1+j*tau*w)
Tau= 1/BW

HighPass
H=K jw*tau/(j*tau*w+1)
Tau= 1/BW

Bode
LP: '''''\ baja en BW
HP /''''' sube en BW
∏ de los filtros
sobrepone


cte=nivel 20log(cte)
ph=0º/ 180º
jw/w0= recta con(0db,w0)
ph=90º
w0/jw= recta descend (0db,w0)
ph=-90º
LP='''''\ -3db en BW
( :=1/(1+jw*tau) )
ph=-arctg(w*BW)
=0(-∞); -45º(BW);-90º(∞) 45º/decada
LowAmp=..../ 3db BW
( :=1+jw*tau)
ph=0(-∞); 45º(BW);90º(∞) 45º/decada


/ :20db/decada
\ :-20db/decada
zeros:arriba=0=>recta por BW
polos:abajo=0=>LP en BW
K<=quitando s//jw
kdb=20logK

=~=~=~=~=
c: 1/jwC
l: jwL
R: R
par z: z1z2/(z1+z2) -{:}-
divtens: Zd/(Zs+Zd) -{:-

∑i=0
∑v=0

Q(V,I) (Cruza con Q(Vth,Vth/Rth)


Schottky
o----|.3 ·---o HF
Zenner
o---|·--D|-Rd----o
//-·|--|C-Rd--//



```