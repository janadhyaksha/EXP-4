<img width="1162" height="722" alt="Half wave rectifier without filter – waveform1" src="https://github.com/user-attachments/assets/bf6c3fbe-4826-40b3-acde-b6390f811f79" /># EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name:** |JANADHYAKSHA G | **Reg. No.:** |26003462|
|---|---|---|---|
| **Date:** |05/12/2008| **Batch / Section:** |26ODJ153|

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

<img width="876" height="1600" alt="WhatsApp Image 2026-12-06 at 7 24 13 PM" src="https://github.com/user-attachments/assets/498eb315-49ad-4caf-893a-4ee0060fde71" />

**Figure 1:** Half wave rectifier without filter

### Half wave rectifier with filter

<img width="642" height="1280" alt="WhatsApp Image 2026-12-06 at 7 24 30 PM" src="https://github.com/user-attachments/assets/89f948b7-e49b-4fd8-8bab-d93a130298d6" />

**Figure 2:** Half wave rectifier with filter

### Full wave bridge rectifier without filter

<img width="1000" height="1599" alt="WhatsApp Image 2026-12-06 at 7 25 39 PM" src="https://github.com/user-attachments/assets/f4dc023f-e699-45ad-9a13-85a713dcabec" />

**Figure 3:** Full wave bridge rectifier without filter

### Full wave bridge rectifier with filter

<img width="477" height="1280" alt="WhatsApp Image 2026-12-06 at 7 25 56 PM" src="https://github.com/user-attachments/assets/62f88c1a-b173-4df4-876c-ef0637b9701e" />

**Figure 4:** Full wave bridge rectifier with filter

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform

<img width="980" height="502" alt="Half wave rectifier without filterwaveform" src="https://github.com/user-attachments/assets/41e9b63a-3a03-4993-824d-8f45d7adc811" />

<img width="1162" height="722" alt="Half wave rectifier without filter – waveform1" src="https://github.com/user-attachments/assets/eb61b777-003c-4658-a583-3c6d9439ff2d" />


**Figure 5:** Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform

<img width="773" height="326" alt="22" src="https://github.com/user-attachments/assets/783aa606-5dc2-4f6a-b819-f5b815300eeb" />

<img width="1047" height="467" alt="21" src="https://github.com/user-attachments/assets/d035d005-a6d0-4785-8101-f0441061e316" />


**Figure 6:** Proteus waveform – half wave rectifier with filter

### Full wave bridge rectifier without filter – waveform

<img width="1033" height="553" alt="31" src="https://github.com/user-attachments/assets/a7898f07-ed65-44ea-8d04-75117bd400cc" />

<img width="1047" height="460" alt="32" src="https://github.com/user-attachments/assets/dbed8823-7ed0-4012-8a86-496ca8b4eb48" />



**Figure 7:** Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform

<img width="1017" height="502" alt="41" src="https://github.com/user-attachments/assets/a6b3b05d-2061-4b93-adbd-f9c5054773ac" />

<img width="942" height="447" alt="42" src="https://github.com/user-attachments/assets/07a74f9e-9f4b-4ab4-921a-152868d56a9e" />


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
