# Three-Phase Converter

This repository presents the design and configuration of the driving algorithm for a three-phase converter with minimal settings.

## Design Configuration

1. **Modulation signals**
   - Three modulation signals.
   - One carrier signal.
   - Trise = Tfall = Tcarrier/2.

2. **Transistor switching**
   - Upper transistor conditional: `V=IF(V(mod1)>V(carrier), 10, -5)`
   - Lower transistor conditional: `V=IF(V(mod2)<V(carrier), 10, -5)`

3. **Coils**
   - L1 = L2 = L3.
   - Rseries = 1m as suggested by LTspice for numerical stability and convergence.
   - Rparallel = 100k (value that makes the curve look good and the simulation swift).
     - Reason: Discharge and dissipate the current stored in the coils.

4. **Resistance at the star point**
   - R1 = R2 = R3 are used for modelling to allow measurements at the star point.
     - Their values influence the current discharge of the coils.

5. **Ideal switches**
   - `.model IDEALSW SW(Ron=10m, Roff=10Meg)`
   - Ron can be any value that makes the simulation swift.
   - Roff is the off resistance.
   - The definition needs to be included in the simulation file.

## Simulation Output

The simulation shows three curves shifted by 120 degrees from one another. When compared with the circuit using MOSFETs as switches, it shows that the 3rd harmonics coupled onto the fundamental waves is not present.