# Logic-Controlled Board – Quartus Project

This repository contains the **Logic Design Lab – Spring 2025** project implemented in **Quartus II**.  
The project demonstrates the design of a **logic-controlled board** where the LED activation sequence depends on the last switch turned off.  
It includes **simulations, block diagrams, FSM design, RC delay circuits, and a 555 timer clock circuit**.

---

##  Repository Contents
- `LogicBoardProject_Quartus.zip` – Full Quartus project files (zipped for easy download).  
- `Report.pdf` – Short report describing the project, design flow, and results.  
- `images/` – Screenshots of Quartus schematics and simulation results.  
- `README.md` – This file.  

---

##  Project Overview
- **Inputs:** 4 toggle switches (SW1–SW4).  
- **Outputs:** 4 LEDs (Red, Green, Blue, Yellow) + optional 7-segment display.  
- **Behavior:**  
  - Default sequence: `1 → 2 → 3 → 4`.  
  - If SW1 last → `1 → 2 → 3 → 4`  
  - If SW2 last → `2 → 3 → 4 → 1`  
  - If SW3 last → `3 → 4 → 1 → 2`  
  - If SW4 last → `4 → 3 → 2 → 1`  
- **Reset Condition:** All switches OFF for 4s → FSM reloads based on last switch.  
- **Special Features:**  
  - Lock/Unlock mechanism based on SW2 at startup.  
  - FSM structured into 4 stages, each enabling one LED at a time.  
  - RC delay circuits for initial state enable & reset.  
  - 555 Timer (astable mode) generates 100 Hz clock signal.  

---

##  Design Structure
1. **Initial State Block**  
   - DEMUX + RC circuit to decide Locked vs FSM mode at power-up.  

2. **FSM Block (4 Stages)**  
   - Each stage corresponds to one LED ON at a time.  
   - Controlled by enable logic based on stored last switch.  

3. **Last Switch-On Block**  
   - Priority encoder (74148) used to store last switch ID.  

4. **Sequence Detector & Reset Block**  
   - 4-input NOR + RC delay for reset condition.  

5. **555 Timer Clock**  
   - Generates 100 Hz square wave (approx. 80% duty cycle).  

---

## ▶ How to Run
1. Download the project:  
   - Click **Code → Download ZIP** or  
   - Clone using `git clone https://github.com/YourUsername/logic-board-quartus.git`  

2. Extract `LogicBoardProject_Quartus.zip`.  
3. Open the `.qpf` file in Quartus II.  
4. Run simulations to verify FSM + LED sequences.  

---

##  Screenshots
*(Add images here — e.g., FSM block, initial state circuit, simulations, etc.)*  
Example:  
![FSM Block](images/fsm_block.png)  

---

##  Learning Outcomes
- Applied **Boolean algebra**, **combinational logic**, and **FSM design**.  
- Used **Quartus modular design** for complex circuits.  
- Implemented timing with **RC delays** and a **555 timer clock**.  
- Understood challenges of hardware debugging and modular testing.  

---

##  Future Work
- Complete hardware implementation (breadboard + soldering).  
- Improve clock circuit duty cycle to 50%.  
- Add extra features (e.g., scrolling display, custom tricks).  

---

##  Author
Project developed for **Logic Design Lab – Spring 2025**  
👤 [Sara Rahme]  
