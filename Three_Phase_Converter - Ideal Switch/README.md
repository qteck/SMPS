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

6. **Series Resistance**
   - R9 = R8 = R7 = R12 = R11 = R10 = 50 Ohms
    - The resistence was added to ease testing of the output patterns. The value was selected experimentally.


## 1. Possible Switching States

Each phase can switch between 0 V and 40 V.

| State | A B C | VA (V) | VB (V) | VC (V) | VN (V) | VAN (V) | VBN (V) | VCN (V) |
|:-----:|:-----:|-------:|-------:|-------:|-------:|--------:|--------:|--------:|
| 1 | 0 0 0 | 00 | 00 | 00 | 0.00 | 0.00 | 0.00 | 0.00 |
| 2 | 1 0 0 | 40 | 00 | 00 | 13.33 | +26.67 | -13.33 | -13.33 |
| 3 | 0 1 0 | 00 | 40 | 00 | 13.33 | -13.33 | +26.67 | -13.33 |
| 4 | 0 0 1 | 00 | 00 | 40 | 13.33 | -13.33 | -13.33 | +26.67 |
| 5 | 1 1 0 | 40 | 40 | 00 | 26.67 | +13.33 | +13.33 | -26.67 |
| 6 | 1 0 1 | 40 | 00 | 40 | 26.67 | +13.33 | -26.67 | +13.33 |
| 7 | 0 1 1 | 00 | 40 | 40 | 26.67 | -26.67 | +13.33 | +13.33 |
| 8 | 1 1 1 | 40 | 40 | 40 | 40.00 | 0.00 | 0.00 | 0.00 |

## 3. Mathematical Relationships

The floating neutral voltage is calculated as:

\[
V_N = \frac{V_A+V_B+V_C}{3}
\]

Individual phase output voltages:

\[
V_{AN}=V_A-V_N
\]

\[
V_{BN}=V_B-V_N
\]

\[
V_{CN}=V_C-V_N
\]


The sum of the three phase-to-neutral voltages is always zero:

\[
V_{AN}+V_{BN}+V_{CN}=0
\]



## Simulation Output

The simulation shows three curves shifted by 120 degrees from one another. When compared with the circuit using MOSFETs as switches, it shows that the 3rd harmonics coupled onto the fundamental waves is not present.