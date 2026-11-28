# Control Practice

PLC programming practice in **CODESYS V3.5 SP22** (IEC 61131-3), run on the CODESYS Control Win soft PLC.

## What's in the project

| Program / object | Language | What it does |
|---|---|---|
| `PLC_PRG` | Structured Text | Machine state machine: `IDLE → RUNNING → DONE`, with a latched `FAULT` state |
| `E_MachineState` | Enumeration (DUT) | The machine's states |
| `PRG_MotorLadder` | Ladder Diagram | Motor start/stop seal-in circuit with a 5-second run timer |
| `Panel` | CODESYS Visualization | Operator HMI: Start/Stop/Reset buttons, jam switch, motor and fault lamps, state display |

## Screenshots

### State machine (Structured Text)
`IDLE → RUNNING → DONE`, with a latched `FAULT` state, edge-triggered start, and start permissives.

![State machine in Structured Text](screenshots/state-machine-st.png)

### Motor seal-in with run timer (Ladder, online)
Live power flow on the soft PLC: Start in parallel with the Motor seal-in contact, in series with Stop and the negated timer-done contact.

![Ladder motor circuit running online](screenshots/ladder-motor-online.png)

### Operator HMI (CODESYS Visualization)
Start/Stop/Reset pushbuttons, a jam switch, motor (green) and fault (red) lamps, and the current machine state.

![Operator HMI panel](screenshots/hmi-panel.png)

## Concepts practiced

- **PLC scan cycle**: logic runs every task cycle, not once
- **Seal-in (latch) circuits** and **fail-safe** normally-closed stop inputs
- **Timers** (`TON`) and **edge detection** (`R_TRIG`) instead of blocking waits
- **State machines** with `CASE` on an enum; outputs derived from the state
- **Fault handling**: detect → stop → latch → display → require cause cleared + reset; start permissives
- **HMI design**: momentary vs. toggle inputs, no logic in the HMI
- The same logic in **Structured Text and Ladder**, and online testing (write vs. force)

## Opening it

1. Install CODESYS Development System V3.5 (free, from the CODESYS Store) with the **LD/FBD** and **Visualization** add-ons.
2. Open `ControlsPractice.project`.
3. Start **CODESYS Control Win** from the system tray, set it as the gateway device, then build, log in, and run.

`.project` is a binary file, so GitHub can't show line-by-line diffs; the key code is summarized above.

## Next

- Connect the state machine to a **Factory I/O** 3D conveyor scene over Modbus TCP
- Rewrite the state machine in **SFC** and in Ladder
