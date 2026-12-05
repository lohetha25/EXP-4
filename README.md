# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name:** |Lohetha S | **Reg. No.:** |26011057 |
|---|---|---|---|
| **Date:** |05/12/2026 | **Batch / Section:** |26ODJ121 |

---

## AIM

To study the half wave and full wave bridge rectifiers with and without filter and to observe their input and output waveforms using Proteus.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Resistor (load) |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO |
| 9 | Connecting wires |
| 10 | Simulation software – Proteus Design Suite |

## THEORY

A rectifier changes AC to DC and is an essential part of a power supply. The unique property of a diode, permitting current to flow in only one direction, is utilised in rectifiers.

### Half wave rectifier

Mains supply is applied to the primary of the step-down transformer. All the positive half cycles of the stepped-down AC supply pass through the diode and all the negative half cycles are eliminated. The peak value of the output voltage is less than the peak value of the input voltage by about 0.6 V because of the voltage drop across the diode. For a half wave rectifier, **Vrms = Vm/2** and **Vdc = Vm/π**, where Vrms is the RMS value of the output, Vdc is the average value of the output and Vm is the peak value of the output.

### Full wave bridge rectifier

During the positive half cycle of the secondary voltage, diodes D1 and D3 are forward biased and D2 and D4 are reverse biased, so current flows through the secondary winding, D1, the load resistor and D3. During the negative half cycle, D2 and D4 are forward biased and D1 and D3 are reverse biased, so current flows through the secondary winding, D2, the load resistor and D4. In both half cycles the current through the load resistor is in the same direction. The peak output voltage is less than the peak input voltage by about 1.2 V due to the drop across two diodes. For a full wave bridge rectifier, **Vrms = Vm/√2** and **Vdc = 2Vm/π**.

### Filters

All rectifier outputs contain a considerable amount of ripple in addition to the DC component. To remove the AC components, a filter is connected at the output of the rectifier. Capacitor input, choke input, RC, CRC, LC and CLC filters are commonly used; the capacitor input filter is the simplest and cheapest. A high-value capacitor C is connected in shunt with the load resistor RL. The capacitor charges to the peak voltage when a half cycle appears at the output. After the peak, the capacitor discharges slowly through RL, since the diode is reverse biased by the capacitor voltage. Before the capacitor voltage drops substantially, the next output cycle arrives and the capacitor recharges to the peak.

## PROCEDURE

1. Wire up the half wave rectifier circuit without capacitor after testing all the components.
2. Switch on the mains supply. Observe the transformer secondary voltage waveform and the output voltage waveform across the load resistor simultaneously on the CRO.
3. Connect the capacitor filter across the load and observe the waveforms. Repeat for different capacitor values.
4. Repeat the above steps for the full wave bridge rectifier.
5. Simulate both rectifiers, with and without filter, in Proteus and capture the input and output waveforms on the virtual oscilloscope.

## CIRCUIT DIAGRAMS

### Half wave rectifier without filter
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/512f7b2e-313d-4caa-8720-3cd4fb60bf7f" />

*[ Insert the half wave rectifier without filter circuit diagram here ]*

**Figure 1:** Half wave rectifier without filter

### Half wave rectifier with filter
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/c1c7c5d6-fc22-415f-b85d-98e019d3ff35" />

*[ Insert the half wave rectifier with filter circuit diagram here ]*

**Figure 2:** Half wave rectifier with filter

### Full wave bridge rectifier without filter
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/d0d54fda-0ea3-4521-96f2-0b31c7d30068" />

*[ Insert the full wave bridge rectifier without filter circuit diagram here ]*

**Figure 3:** Full wave bridge rectifier without filter

### Full wave bridge rectifier with filter
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/af5d5074-fca1-4f91-9b8e-6334f0fc18e8" />

*[ Insert the full wave bridge rectifier with filter circuit diagram here ]*

**Figure 4:** Full wave bridge rectifier with filter

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform
<img width="1747" height="842" alt="image" src="https://github.com/user-attachments/assets/8824fade-5a87-4469-a8d8-9c3209383a8f" />
<img width="1383" height="635" alt="image" src="https://github.com/user-attachments/assets/f342450b-f0ad-483d-a1f3-0054bf49ba2c" />

*[ Paste the Proteus half wave rectifier without filter waveform screenshot here ]*

**Figure 5:** Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform

<img width="1387" height="771" alt="image" src="https://github.com/user-attachments/assets/3317b85f-5941-4b60-a99c-7f7cce62e06b" />
<img width="1405" height="651" alt="image" src="https://github.com/user-attachments/assets/e15d7356-fb41-46f0-a69a-5c223866c302" />

*[ Paste the Proteus half wave rectifier with filter waveform screenshot here ]*

**Figure 6:** Proteus waveform – half wave rectifier with filter

### Full wave bridge rectifier without filter – waveform
<img width="1195" height="545" alt="image" src="https://github.com/user-attachments/assets/cb697d38-d1bd-49d0-88fa-67d44ea2fb32" />
<img width="1390" height="641" alt="image" src="https://github.com/user-attachments/assets/417a9950-6b05-4a2a-ab8c-1be83f1c5adf" />

*[ Paste the Proteus full wave bridge rectifier without filter waveform screenshot here ]*

**Figure 7:** Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform
<img width="1031" height="872" alt="image" src="https://github.com/user-attachments/assets/04857782-63ce-40a4-a5fa-9fa401ddcb6f" />
<img width="1422" height="590" alt="image" src="https://github.com/user-attachments/assets/5a7a269b-49e4-42d1-ae70-d0a1f21e3ba5" />

*[ Paste the Proteus full wave bridge rectifier with filter waveform screenshot here ]*

**Figure 8:** Proteus waveform – full wave bridge rectifier with filter

## FORMULAE

### A. Half wave rectifier

- Average (DC) voltage: **Vdc = Vm / π**
- Average (DC) current: **Idc = Im / π**
- RMS voltage: **Vrms = Vm / 2**
- RMS current: **Irms = Im / 2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 1.21**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 40.6 %**
- Form factor: **FF = Vrms / Vdc = 1.57**
- Peak factor: **PF = Vm / Vrms = 2**
- Peak inverse voltage: **PIV = Vm**

### B. Full wave bridge rectifier

- Average (DC) voltage: **Vdc = 2Vm / π**
- Average (DC) current: **Idc = 2Im / π**
- RMS voltage: **Vrms = Vm / √2**
- RMS current: **Irms = Im / √2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 0.482**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 81.2 %**
- Form factor: **FF = Vrms / Vdc = 1.11**
- Peak factor: **PF = Vm / Vrms = √2 = 1.414**
- Peak inverse voltage: **PIV = Vm**

### C. With capacitor filter

- Half wave: **γ = 1 / (2√3 f C RL)**
- Full wave bridge: **γ = 1 / (4√3 f C RL)**

### D. Regulation

- **% Regulation = (VNL − VFL) / VFL × 100**

Vm – peak output voltage; Im – peak load current (Im = Vm / RL); RL – load resistance; f – supply frequency (50 Hz); C – filter capacitance; VNL – no-load voltage; VFL – full-load voltage.

## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.
