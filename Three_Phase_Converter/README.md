\# Three-Phase Converter



This repository presents the design and configuration of the driving algorithm for a three-phase converter with minimal settings.



\## Modulation Signals



\- Three modulation signals.

\- One carrier signal.

\- Trise = Tfall = Tcarrier/2.



\## Transistor Switching



\- Upper transistor conditional: `V=IF(V(mod1)>V(carrier), 10, -5)`

\- Lower transistor conditional: `V=IF(V(mod2)<V(carrier), 10, -5)`



\## Coils



\- L1 = L2 = L3.

\- Rseries = 1m as suggested by LTspice for numerical stability and convergence.

\- Rparallel = 100k (value that makes the curve look good and the simulation swift).

\- Reason: Discharge and dissipate the current stored in the coils.



\## Resistance at the Star Point



\- R1 = R2 = R3 are used for modelling to allow measurements at the star point.

\- Their values influence the current discharge of the coils.



\## Simulation Output



The output measured between the coils L1, L2, L3 and the resistors R1, R2, R3 shows overlapping curves with a 120-degree phase shift between them. The shape of the waves suggests the presence of third harmonics, as indicated by the characteristic curvature around the peaks. The suspected source of interference is the MOSFETs used. The third harmonics may be eliminated in the simulation by replacing the MOSFETs with ideal switches.

