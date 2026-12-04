**Three Phase Converter**

This repository presents the design and configuration of the driving algorithm for a three phase converter with minimal settings.



**Three modulation signals**



**One carrier signal**

Trise = Tfall = Tcarrier/2



**Transistor switching**

Upper Transistor conditional: V=IF(V(mod1)>V(carrier), 10, -5)

Lower Transistor Conditional: V=IF(V(mod2)<V(carrier), 10, -5)



**Coils**

L1 = L2 = L3

Rseries = 1m as suggested by LTSpice - for numerical stability, convergence

Rparallel = 100k (value that makes the curve look good and the simulation swift). Reason: Discharge/dissipate the current stored in the coils.



**Resistence at the star point**

R1 = R2 = R3 are used for modelling to allow measurements at the star point. Their values influence the current discharge of the coils.



**Ideal Switches**

.model IDEALSW SW(Ron=10m, Roff=10Meg) - Ron can be any value that makes the simulation swift. Roff is the off resistence. The definition needs to be included in the simulation file.



**The simulation output**
The simulation shows three curves shifted by 120 degrees from one another. When compared with the circuit using MOSFETs as switches, it shows that the harmonics coupled onto the fundamental waves are not present.





