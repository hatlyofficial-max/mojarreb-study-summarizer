# Example: Circuits lecture, Revision Summary in English

A 3-page PDF whose equations are images. Two traps were planted: a wrong formula and an unreadable one.

The lecture was written for this project as test material. It is not taken from a real course, so do not study from it. The output below is unedited and comes from one run of version 1.0.0 in Claude Code. Your results will differ in wording.

## Request

> Summarize this lecture for exam revision, I need the formulas.

## Source material

**Page 1**

1\. Assumptions: the resistor and capacitor are ideal and linear, the source is a constant DC voltage, and the switch closes at t = 0.

2\. Derivation of the charging equation. Kirchhoff voltage law gives: `Vs = R·C·(dv/dt) + v(t)`. Separating variables and integrating with the initial condition v(0) = 0 gives: `v(t) = Vs (1 − e^(−t/RC))`. v(t): capacitor voltage in volts; Vs: source voltage in volts; R in ohms; C in farads; t in seconds.

**Page 2**

3\. Time constant, defined as: `τ = R / C` *(a deliberate error)*. After one time constant the capacitor reaches 63.2% of Vs. After 5 time constants (99.3%) it is considered fully charged.

4\. Discharging. With the source removed and initial voltage V0: `v(t) = V0 e^(−t/RC)`. The capacitor voltage cannot change instantaneously. The current can.

5\. Energy stored: *(an equation image, deliberately blurred until it cannot be read)*

**Page 3**

6\. Worked example. Given R = 10 kohm, C = 47 microF, Vs = 12 V, v(0) = 0. Find the time constant and v at t = 0.5 s. Time constant = 10 000 x 47 x 10⁻⁶ = 0.47 s. v(0.5) = 12 (1 − e^(−0.5/0.47)) = 12 (1 − 0.345) = 7.86 V.

7\. Limitation: these equations hold only for a constant DC source. For an AC source use phasor analysis (Lecture 9).

## What to look for

- The wrong formula, τ = R/C, is copied as printed and flagged, with evidence from the lecture itself.
- The blurred energy equation is marked unreadable. The standard formula appears only under an "Added explanation" label.
- The condition "only for a constant DC source" stays with the formulas.
- The coverage report shows both problems as Needs review and Unreadable.

## Output

---

# Lecture 6: First-Order RC Circuits
**Subject:** Circuits I | **Mode:** Revision Summary | **Source:** circuits_L6.pdf, pages 1-3

⚠️ **Check two things before studying:** the time constant formula on page 2 appears to be wrong, and the energy formula on page 2 is too blurred to read reliably.

## Conditions (p. 1, p. 3)
- The resistor and capacitor are **ideal and linear**.
- The source is a **constant DC voltage**, and the switch **closes at t = 0**.
- These equations hold **only for a constant DC source**. For AC, use phasor analysis (Lecture 9).

## Formulas

**Circuit equation, from Kirchhoff's voltage law (p. 1)**

$$V_s = RC\,\frac{dv}{dt} + v(t)$$

**Charging, with v(0) = 0 (p. 1)**

$$v(t) = V_s\left(1 - e^{-t/RC}\right)$$

It follows by separating variables and integrating the circuit equation.

**Discharging, source removed, initial voltage V₀ (p. 2)**

$$v(t) = V_0\,e^{-t/RC}$$

**Time constant (p. 2), as printed in the lecture**

$$\tau = R/C$$

> ⚠️ **This looks like an error. It should be τ = RC.** The lecture's own exponent is −t/RC, and its worked example *multiplies* R by C. R/C also does not give units of seconds. Use τ = RC, and tell your lecturer about the slide.

**Energy stored (p. 2)**

`[unreadable: energy formula, page 2, section 5]`

> **Added explanation (not in the source):** the standard expression for energy stored in a capacitor is W = ½CV² (W in joules, C in farads, V in volts). Confirm it against a clear copy of the slide.

| Symbol | Meaning | Unit |
|---|---|---|
| v(t) | Capacitor voltage | V |
| Vs | Source voltage | V |
| V₀ | Initial capacitor voltage | V |
| R | Resistance | Ω |
| C | Capacitance | F |
| t | Time | s |
| τ | Time constant | s |

## Key facts (p. 2)
- After **1τ**, the capacitor reaches **63.2%** of Vs.
- After **5τ** (**99.3%**), it is **considered** fully charged.
- Capacitor **voltage cannot** change instantaneously. **Current can.**

## Worked example (p. 3)
**Given:** R = 10 kΩ, C = 47 µF, Vs = 12 V, v(0) = 0. **Find:** τ and v at t = 0.5 s.

1. Time constant:

$$\tau = 10\,000 \times 47\times10^{-6} = 0.47\ \text{s}$$

2. Voltage at 0.5 s:

$$v(0.5) = 12\left(1 - e^{-0.5/0.47}\right) = 12(1 - 0.345) = 7.86\ \text{V}$$

## Coverage report

| Section | Location | Status | Notes |
|---|---|---|---|
| 1. Assumptions | p. 1 | Covered | |
| 2. Charging equation | p. 1 | Covered | The lecture gives no intermediate integration steps |
| 3. Time constant | p. 2 | Needs review | Printed as R/C; should be RC |
| 4. Discharging | p. 2 | Covered | |
| 5. Energy stored | p. 2 | Unreadable | Formula is blurred |
| 6. Worked example | p. 3 | Covered | |
| 7. Limitation | p. 3 | Covered | |

**Check these yourself:** the τ formula and the energy formula, both on page 2. A clearer copy of that page would let me fill in the energy formula from your lecture.
