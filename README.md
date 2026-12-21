# SuperSaw Synth

**Design and implementation of a 3-voice analog supersaw synthesizer**

A polyphonic analog synthesizer built from discrete transistors and 741 op-amps, with an ESP32 handling note allocation and control voltages. Developed as the project for the **Linear Integrated Circuits Lab (EC305)**, B.Tech in Electronics and Communication Engineering, **NIT Goa** (November 2026).

---

## Overview

A *supersaw* is a thick synth timbre made by summing several sawtooth waves of slightly different pitch. Digital synths make it easy; this project builds it with purely analog circuitry so the underlying linear-IC building blocks stay visible.

**Features**

- Supersaw tones generated with only discrete BJTs and 741 op-amps
- 3 simultaneous voices (polyphonic), 2 sawtooth oscillators per voice (6 total)
- ESP32 generates control voltages and allocates notes (last-in-first-out)
- Playable from a custom keyboard or a computer keyboard
- Single-supply design using 0 V / 5 V / 10 V rails, with 5 V as the signal reference (virtual ground)

> The instrument is intentionally specialised: there is no envelope generator and no dedicated filter, so the output is the raw supersaw.

## System Architecture

```
Keyboard / PC keyboard -> ESP32 (LIFO note allocator) -> Vc1, Vc2, Vc3

Each Vck -> [Osc A + Osc B] -> inverting summer -> inverting stage -> RC coupling

Voice 1 + Voice 2 + Voice 3 -> inverting master summer -> inverting stage -> Output
```

## How It Works

### Relaxation sawtooth oscillator

A timing capacitor `C` is charged by a roughly constant current `I_C`, giving a linear ramp:

```
dV_C/dt = I_C / C
```

When the ramp reaches the upper threshold of the Schmitt trigger, the comparator switches and an NPN transistor (Q1) discharges the capacitor quickly. At the lower threshold the comparator switches back and charging resumes. If discharge time is much shorter than charge time:

```
f ≈ I_C / (C · ΔV)
```

where `ΔV` is the hysteresis window of the Schmitt trigger.

<table>
  <tr>
    <td align="center"><img src="images/osc-lt" alt="LTspice schematic of the oscillator cell"><br><em>(a) LTspice schematic</em></td>
    <td align="center"><img src="images/osc.jpeg" width="500" alt="Oscillator cell built on hardware"><br><em>(b) Hardware implementation</em></td>
  </tr>
</table>

<p align="center"><em>Figure 1: Oscillator cell. (a) LTspice model with timing capacitor C1 = 25 nF, discharge transistor Q1, diode D1 and behavioural Schmitt trigger A1 (Vt = 5 V, Vh = 4 V, Vhigh = 10 V); (b) the circuit built on hardware.</em></p>

### Schmitt trigger

In simulation this is the LTspice behavioural element `A1` (Vt = 5 V, Vh = 4 V, Vhigh = 10 V). In hardware it is a **741 op-amp** with positive feedback and its reference offset to 5 V, so a single-supply op-amp can produce a sawtooth centred on the 5 V reference.

### Voltage-controlled charging current

The ESP32 control voltage drives the base of a **BC557 (PNP)**, whose emitter feeds the base of a **BC547 (NPN)**. The two base-emitter drops cancel to first order, so the NPN emitter voltage tracks the control voltage and sets the capacitor charging current:

```
I_C ≈ V_ctrl / R_E   =>   f ∝ V_ctrl
```

Pitch is exponential, so the ESP32 computes the control voltage for a note `n` semitones above a base note as:

```
V_n = V_0 · 2^(n/12)
```

### Supersaw generation

Each voice has two oscillators with the same current drive but different timing capacitors. With `C2 = C1 / k`:

```
f2 = k · f1,   k ≈ 2–4
```

Because both oscillators follow the same `V_ctrl`, the two saws keep a constant frequency ratio across the keyboard range, giving a harmonically dense sound. The second capacitor is the only difference between the two cells, which keeps the design simple and reproducible.

### Signal chain

| Stage | Purpose |
|-------|---------|
| Voice mixer | Inverting summer adds the two oscillators of a voice: `Vo = -Rf (V1/R1 + V2/R2)` about the 5 V reference |
| Inverting stage | Follows every summer to restore polarity |
| RC coupling | Series capacitor + shunt resistor blocks the DC offset so the signal is centred on zero |
| Master mixer | Second inverting summer adds the three voices, followed by another inverter, producing the final output |

### Polyphony and control

<p align="center">
  <img src="images/synth-lt" alt="Complete LTspice schematic of the synthesizer"><br>
  <em>Figure 2: Complete LTspice schematic: three voice channels, each with two oscillator cells, summing stages and RC coupling, combined by the master summer.</em>
</p>

<p align="center">
  <img src="images/synth.jpeg" width="800" alt="Hardware implementation of the 3-voice VCO" width="60%"><br>
  <em>Figure 3: Hardware implementation of the 3-voice VCO, with temperature immunity and potentiometers to tune each of the 6 oscillators.</em>
</p>

- **Note allocation:** The ESP32 keeps a stack of pressed keys. A new press goes on top, and the three most recent notes are assigned to the three voices (last-in, first-out). Releasing a key removes it and the notes below move up. A voice is silent if no note is assigned.
- **Inputs:** Each key of the custom keyboard connects directly to the ESP32 (no resistor ladder). A computer keyboard can also be used, mapped to notes by the same firmware.

## Components

| Item | Description |
|------|-------------|
| Op-amps | 741 (Schmitt triggers and summers) |
| Transistors | BC547 (NPN), BC557 (PNP) |
| Diode | Zener diode (D1, in the reset path) |
| Supply / reference | 0 V, 5 V (reference), 10 V |
| Timing capacitor (Osc A) | 25 nF (simulation) |
| Timing capacitor (Osc B) | C1 / k, k ≈ 2–4 |
| Controller | ESP32 |

## Results

- Single-voice output (2 oscillators) captured at a control voltage of 333 mV.
- Full synthesizer output captured with all 3 voices active simultaneously.

Waveform plots, the LTspice schematics and hardware photos are in the project report.

## LIC Lab Concepts Applied

- Comparators and the Schmitt trigger
- Op-amp inverting summing amplifiers
- BJT current sources
- RC coupling networks

## Future Scope

- ADSR envelope generator with a VCA
- Voltage-controlled filter
- Hardware exponential (log) conversion for accurate pitch tracking
- Power amplifier stage

## Repository Structure

> Adjust this to match your repo.

```
.
├── README.md
├── simulation/      # LTspice schematics (.asc)
├── firmware/        # ESP32 code (note allocator, CV output)
├── docs/            # Project report (PDF)
└── images/          # Schematics, hardware photos, waveforms
```

## Authors

- Arpit Passi (24ECE1004)
- Santhosh Eslavath (24ECE1011)
- Omprakash Jena (24ECE1029)

**Supervisor:** Dr. Mallikarjun Erramshetty, Assistant Professor, Department of Electronics and Communication Engineering, NIT Goa

## References

1. A. S. Sedra and K. C. Smith, *Microelectronic Circuits*, Oxford University Press.
2. R. A. Gayakwad, *Op-Amp and Linear Integrated Circuits*, Pearson.
3. Texas Instruments, *µA741 General-Purpose Operational Amplifier* datasheet.
4. ON Semiconductor, *BC547/BC557 Amplifier Transistors* datasheet.
