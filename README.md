 Metal Corrosion Simulation - Interactive Educational Tool

 🌟 Overview
The Metal Corrosion Simulation is an interactive educational tool that allows users to explore the dynamics of chemical corrosion in a virtual simulation environment. Developed using the p5.js library, this project creates an engaging visual experience to understand how various environmental factors affect the corrosion rate of different metals.

🎯 Project Goals
Provide an interactive model for studying chemical corrosion phenomena

Simplify complex scientific concepts through visual simulation

Enable students and researchers to conduct virtual experiments

Raise awareness about the importance of preventive maintenance for metal structures
🎮 Interactive Control
Add corrosion pits manually or randomly

Designate hot spots to study thermal effects

Complete control system via mouse and keyboard

Visual control buttons for play, pause, and reset functions

🔬 Realistic Simulation
Temperature effects: Increased corrosion rate with higher temperatures

Humidity effects: Accelerated corrosion in humid environments

pH effects: Enhanced corrosion in acidic or alkaline environments

Coating protection: Reduced corrosion rate with thicker coatings

🛡️ Supported Metal Types
Regular Steel - Standard corrosion resistance
Aluminum - 50% higher resistance
Copper - 100% higher resistance
Stainless Steel - 200% higher resistance


Advanced Controls
Modifying Environmental Factors:

Temperature Control:
- Key 1: Increase temperature (+5°C)
- Key 2: Decrease temperature (-5°C)

Humidity Control:
- Key 3: Increase humidity (+10%)
- Key 4: Decrease humidity (-10%)

pH Level Control:
- Key 5: Increase pH (+1)
- Key 6: Decrease pH (-1)

Coating Thickness Control:
- Key 7: Increase coating thickness (+10%)
- Key 8: Decrease coating thickness (-10%)

Changing Metal Type:
- Key Q: Regular Steel
- Key W: Aluminum
- Key E: Copper
- Key T: Stainless Steel



#  Main Control Panel          
 [START]  [PAUSE]  [RESET]  [ADD PITS]
 [HOT SPOT] [CLEAR ALL]              


Available Buttons:
1. START: Begin simulation
2. PAUSE: Pause simulation
3. RESET: Complete reset
4. ADD PITS: Add 3 random pits
5. HOT SPOT: Add random hot spot
6. CLEAR ALL: Remove all pits and hot spots


🎮 Control Guide

Mouse Controls

Action         Location              Function
Left Click      Grid               Add corrosion pit
Right Click     Grid               Add hot spot
Click           Buttons            Execute function

Keyboard Shortcuts

Key            Function                         Category
SPACE          Start/Pause                      Control
R               Reset                           Control
A              Add 3 pits                       Addition
H              Add hot spot                     Addition
1/2     Increase/Decrease Temperature          Environment
3/4    Increase/Decrease Humidity              Environment
5/6       Adjust pH Level                      Environment
7/8       Adjust Coating Thickness              Protection
Q/W/E/T   Change Metal Type                      Metal





📊 Interpreting Results
Color Guide in Simulation:
Color	State	Scientific Explanation
🔵 Blue	Intact Metal	Metal surface retains original properties without chemical impact
🔴 Red	Active Corrosion	Metal oxidation actively occurring with assisting factors
⚫ Gray	Complete Corrosion	Metal completely loses structural and functional properties
🟠 Orange	Hot Spot	Area with accelerated corrosion due to special conditions

<img width="1001" height="660" alt="image" src="https://github.com/user-attachments/assets/e0903370-8829-4e6e-b600-12a2c6eacc63" />


<img width="958" height="487" alt="image" src="https://github.com/user-attachments/assets/983fba5a-d0e3-4d3b-88a9-b0d44dd1f0e2" />



Example: at a temperature of 50

<img width="940" height="657" alt="image" src="https://github.com/user-attachments/assets/893657d9-fe93-4d4d-9f6a-161a763de103" />

Example: at a temperature of 5
<img width="973" height="642" alt="image" src="https://github.com/user-attachments/assets/d31bf83b-e357-4888-9542-d24a2f61af17" />





The following photos show the corrosion according to the different type of metal with the constancy of the rest of the parameters


<img width="986" height="667" alt="image" src="https://github.com/user-attachments/assets/3f1d87ab-c9ed-49bb-b4e8-442cfee012db" />

<img width="934" height="651" alt="image" src="https://github.com/user-attachments/assets/d3e6a38e-6bcf-47fa-b299-334d39a10280" />

<img width="866" height="659" alt="image" src="https://github.com/user-attachments/assets/dc896e30-ea56-4359-9d9a-3150d3545cb7" />

<img width="1006" height="648" alt="image" src="https://github.com/user-attachments/assets/173752f3-2abf-45eb-8bef-67ac97081970" />




https://github.com/user-attachments/assets/7b626b70-90e7-42a8-9ef0-631b8c65460b




🔬 Scientific Equations

📐 Fundamental Equations

1. Corrosion Rate
R = 0.02 × (1 + (T-25)/50) × (1 + (H-50)/100) × f(pH) ÷ M × (1 - C/200)

2. pH Effect
f(pH) = 2.0  (pH < 4 or pH > 10)
       = 1.5  (4 ≤ pH < 6 or 8 < pH ≤ 10)
       = 1.0  (6 ≤ pH ≤ 8)

3. Metal Resistance
Metal              M        Effect
Iron/Steel        1.0       100%
Aluminum          1.5       67%
Copper            2.0       50%
Stainless Steel   3.0       33%

4. Corrosion Spread
P(spread) = 5 × R × U[0,1]

5. Cell State
State = 2  if d < r-1   (Complete corrosion)
      = 1  if r-1 ≤ d < r (Active corrosion)
      = 0  if d ≥ r       (Intact)
Where:

· d = Distance from pit center
· r = Pit radius

6. Hot Spots
R(local) = R × 2  (Inside hot spot)
        = R × 1  (Outside hot spot)


🏆 Project Summary

📈 Outputs and Applications

Practical Applications:

· Engineering Education: Practical understanding of corrosion phenomena
· Scientific Research: Testing hypotheses and environmental factor impacts
· Industry: Studying effectiveness of protective materials
· Training: Developing competencies of engineers and technicians

Expected Results:

· Clear understanding of corrosion propagation mechanisms
· Evaluation of different environmental factor impacts
· Comparison of effectiveness of various protection methods
· Development of effective preventive strategies


name : ghaithaa ibrahim
https://editor.p5js.org/ghaithaa-ib/sketches/1r-C9Lysq
