# Son Tung Dang

**Mechatronic systems engineering student — test & verification and industrial process control.**

I work on turning bench data into models, specifications, and validated behaviour: system
identification and offline tuning, control design, and verification pipelines. I'm comfortable
at the electronics↔control boundary and building toward PLC / industrial automation.

🎓 B.A.Sc. Mechatronic Systems Engineering, Simon Fraser University — expected **Dec 2027**

📜 Siemens Certified Mechatronic Systems Assistant (SMSCP Level 1) — *in progress, exam Jan 2027*

---

### Control & Systems
- **[PEM Fuel Cell Cathode Degradation](https://github.com/dangtom700/Cathode-Degradation-of-PEMFC)** — modelling, optimization & adaptive-MPC control study on a published PEMFC durability dataset: EIS + polarization analysis to ~2300 h, a physics-informed single-cell voltage/degradation model, operating-setpoint optimization (fmincon/GA), and an adaptive-MPC fuel-cell/battery controller in Simulink (MISO state-of-charge; MIMO adding temperature and degradation-rate penalties). *(MSE 422/426; simulation study on a third-party dataset.)*
- **[Marine Control Sandbox](https://github.com/dangtom700/Tug-Boat-Game)** — real-time multi-tugboat simulator on a physically-grounded plant; implemented and benchmarked 16 controllers (PID, LQR, SMC, MPC, fuzzy, neural, behaviour-cloning) in shadow-mode.
- **[Discrete-Time Controller Toolbox](https://github.com/dangtom700/Controller-Toolbox)** — a personal C++20 library I built to learn control implementation end to end: a broad set of controllers and estimators behind one interface with Python bindings, checked against textbook and paper results. A study project and an experiment in AI-assisted development — not production or adopted software (MATLAB/Simulink is still the real tool here).

### Test / Verification & Embedded
- **[DC-Motor Control & Pneumatic Launcher (MSE 312)](https://github.com/dangtom700/potato)** — designed and hardened a motor-drive board (H-bridge, star grounding, snubber), ran system ID from 100 Hz pressure logs, and built an event-driven control state machine validated with 33 host unit tests. *(team; my electronics / control / analysis.)*
- **[Smart Fan Controller — 8051](https://github.com/dangtom700/microcontroller8051)** — PWM fan driver in C / 8051 assembly with timer edge-capture tachometer measurement, cross-checked against the datasheet duty-cycle curve. *(team.)*

### Industrial / Process Control
- **[VFFS Rice-Brick Packaging Machine](https://github.com/dangtom700/vffs-rice-packaging)** — self-directed design & regulatory specification for a vertical form-fill-seal line with multi-head weigher: FRS + KPIs, a detail-design analysis that stress-tests its own targets, OIML fill-quantity derivation, and a Canadian regulatory/compliance spec. *(Specification study, not a built machine.)*
- **[LabVIEW Assembly-Line Control (MSE 310)](https://github.com/dangtom700/mse310-labview-assembly-line)** — assembly-line control logic with a real-time operator GUI and power-loss state recovery. *(team.)*

### Mechanical & CAD
- **[Residential Garage-Door Opener (MSE 320)](https://github.com/dangtom700/mse320-garage-door-opener)** — machine-design project: full manufacturing drawing package (GD&T, tolerancing) for a 3-stage spur-gear drive, plus the control-side plant model and SolidWorks Motion validation. *(team of 5.)*
- **[Wind-Turbine Blade Material Selection (MSE 220)](https://github.com/dangtom700/mse220-wind-blade-selection)** — mechanical + eco-audit of 100+ materials in Granta EduPack with a penalty-function ranking. *(team.)*
- **[Test-Tube Handling Robot Arm (MSE 429)](https://github.com/dangtom700/MSE429_project)** — 3-DOF arm kinematics (DH / IK / Jacobian) in Simscape Multibody; design iterated toward a manufacturable build. *(team; sim-focused.)*

### Data / ML
- **[ML for Mechatronics](https://github.com/dangtom700/data_analytic_project)** — end-to-end pipelines for diagnostics/monitoring (data cleaning, feature engineering, model selection), including a smart-streetlight energy-optimization study.
- **[StudyApp — Content-Based PDF Retrieval](https://github.com/dangtom700/StudyApp_V2_May18_2024)** — polyglot retrieval engine (Python ingest → SQLite + a C++ TF-IDF / relational-distance engine) over 6,000+ indexed documents.
- **[Capstone Theme Analysis](https://github.com/dangtom700/capstone_project_analysis)** — NLP study of 753 engineering capstone abstracts (clustering + similarity).

---

📫 [LinkedIn](https://www.linkedin.com/in/son-tung-dang-206806183) · open to co-op / internship roles in test & verification, controls, and industrial automation.
