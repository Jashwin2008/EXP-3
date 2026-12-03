## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:Jashwin G** | | **Reg. No.:26019238** | |
|---|---|---|---|
| **Date:30.11.2026** | | **Batch / Section:26ODJ166** | |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram

<img width="591" height="292" alt="{AE976624-64D1-4AA6-87F2-312767282A80}" src="https://github.com/user-attachments/assets/dfd2b45a-2eab-4696-ba99-e0684be19a6e" />


**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection
<img width="599" height="344" alt="{8041A8D2-B10F-4680-B7D2-D234C80D2C79}" src="https://github.com/user-attachments/assets/4f103078-87fe-4fa8-8309-ac236ced886d" />


*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*


## B. CROSS CONNECTION

### Circuit diagram

<img width="606" height="341" alt="{814D354B-9997-477B-9CA4-0978BA87794C}" src="https://github.com/user-attachments/assets/2f5fd9ce-5feb-4d6f-8ee9-9fe25c4f8fbe" />


**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*

<img width="599" height="364" alt="{0017391C-866A-459A-A7E4-5547330A1970}" src="https://github.com/user-attachments/assets/8f981d97-efbc-4eb9-9e41-e2830d65c822" />


## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation

<img width="594" height="386" alt="{D63BCDBE-C47F-4F92-8C35-4BAF1F558AC6}" src="https://github.com/user-attachments/assets/609e5ebf-c2b4-4ab5-bd23-9f55ae43cce8" />

<img width="603" height="354" alt="{4CC2142C-BD9F-4D8B-868B-B23D990214A1}" src="https://github.com/user-attachments/assets/f7483356-fd88-47ab-ab0a-8d50eda42e7f" />

**Figure 3:** Proteus simulation – direct connection

### B. Cross connection – simulation

<img width="568" height="369" alt="{D7FEAFC7-BF18-4D60-8A99-2F36EBBE585B}" src="https://github.com/user-attachments/assets/fa2f00cb-fca4-4857-8c1d-5c0a7ccd1e08" />
<img width="559" height="362" alt="{12AADDD8-BCC5-4D18-AE7D-10C014271CCE}" src="https://github.com/user-attachments/assets/02b5b639-c27b-4a1e-8a5a-c81010ccdebc" />


**Figure 4:** Proteus simulation – cross connection

## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
