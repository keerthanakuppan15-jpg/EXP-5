# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** |KEERTHANA K| **Reg. No.:** | 25018265|
|---|---|---|---|
| **Date:** | 01/12/2026| **Batch / Section:** |26ODJ102 |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="1600" height="1041" alt="image" src="https://github.com/user-attachments/assets/f77ecefb-2296-46eb-b493-607177d741ad" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1600" height="1272" alt="image" src="https://github.com/user-attachments/assets/47421944-9aa8-4258-85aa-1cbba874c62a" />


**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="1168" height="606" alt="Screenshot 2026-11-14 105228" src="https://github.com/user-attachments/assets/f65b2d66-efb3-4a03-9c62-84579dcbe2c7" />



**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="1177" height="595" alt="image" src="https://github.com/user-attachments/assets/6fadbb5a-b66c-4e81-a320-fe0026528264" />


**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = 200 Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 | 3.0 | 2.00 |
| 2 | 6.0 | 4.00 |
| 3 | 9.0 | 6.00 |
| 4 | 12.0 | 6.23 |
| 5 | 15.0 | 6.25 |
| 6 | 18.0 | 6.27 |
| 7 | 22.0 | 6.30 |
| 8 | 25.0 | 6.32 |

### B. Load regulation (Vin = 25 V, constant; VNL = 6.36 V)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 | 20 | 4.17 |
| 2 | 50 | 6.22 |
| 3 | 100 | 6.29 |
| 4 | 200 | 6.32 |
| 5 | 300 | 6.32 |
| 6 | 500 | 6.33 |
| 7 | 750 | 6.34 |
| 8 | 1000 | 6.35 |
## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1526" height="1076" alt="image" src="https://github.com/user-attachments/assets/1d99191c-d4d1-436a-aae1-bf94eb5e670a" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1496" height="878" alt="image" src="https://github.com/user-attachments/assets/1f6a084a-ed55-422c-9627-3e3866d7008c" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
