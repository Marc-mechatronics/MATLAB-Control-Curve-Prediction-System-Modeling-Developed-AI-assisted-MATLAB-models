# Automatic Control Project — DC Motor Speed Control System (MEC 2302)

A closed-loop DC motor speed control system modeled and simulated in MATLAB/Simulink, 
implementing transfer function derivation, block diagram reduction, and PID controller 
tuning for a Motor-Generator set with tachogenerator feedback.

## System Overview
The system consists of four cascaded blocks with unity-style feedback:
- **Amplifier (Ga):** Converts error signal to generator field current — Ka = 4 A/V
- **Generator (Gg):** Converts field current to output voltage — Kg = 50 V/A
- **Motor (Gm):** Derived from electrical & mechanical equations — Gm = 1.5 / (6s + 2.25)
- **Tacho Generator H(s):** Feedback sensor — Kt = 0.2 V/rad/s

## Closed-Loop Transfer Function
T.F = 300 / (6s + 62.25)

## Initial System Step Response Results
| Parameter | Value |
|---|---|
| Rise Time | 0.21176 s |
| Settling Time | 0.37707 s |
| Overshoot | 0% |
| Steady-State Speed | 4.8193 rad/s |
| Steady-State Error (speed) | 0.18072 rad/s |
| Steady-State Error (voltage) | 0.036145 V |

## PID Controller
Tuned in Simulink to improve transient response and reduce steady-state error.

| Constant | Value |
|---|---|
| Kp | 1.8 |
| Ki | 2.2 |
| Kd | 0.06 |

## PID Step Response Results
| Parameter | Value |
|---|---|
| Rise Time | 0.4365 s |
| Peak Time | 1.0998 s |
| Overshoot | 8.2318% |
| Settling Time | 2.3612 s |
| Steady-State Error | 0 (eliminated by integral action) |

## Technologies
`MATLAB` `Simulink` `Control Systems Theory` `PID Tuning` 
`Transfer Functions` `Block Diagram Reduction` `Step Response Analysis`

## Repository Contents
- `/matlab` — Motor.slx and PID.slx Simulink models
- `/scripts` — MATLAB scripts for step response and Ess calculations
- `/report` — Full project report (PDF)

## Course Info
Course: MEC 2302 — Automatic Control
Supervised by: Dr. Ahmed Kadry
Helwan National University — Robotics & Mechatronics
