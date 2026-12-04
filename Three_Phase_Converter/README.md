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



**The simulation output**

The output measured between the coils L1, L2, L3 and the resistors R1, R2, R3 shows overlapping curves with a 120-degree phase shift between them. The shape of the waves suggests the presence of third harmonics, as indicated by the characteristic curvature around the peaks. The suspected source of interference is the MOSFETs used. The 3rd harmonics may be eliminated in the simulation by replacing the mosfets with ideal switches.

