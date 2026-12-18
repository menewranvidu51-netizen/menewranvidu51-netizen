# Embedded systems and robotics

I'm an engineering undergraduate interested in how small devices sense movement and respond to it. I work with ESP32 and STM32 boards, design PCBs and use Python to test what my firmware measures.

## Current project · Gesture recognition glove

I'm prototyping a single glove for recognizing a small set of Sinhala Sign Language gestures. My goal is to run recognition on the glove without a camera or a constant internet connection.

The current simulation streams **12 sensor channels** from an ESP32 in Wokwi to a Python application. An LSTM looks at 150 samples at a time and updates its prediction every 25 samples.

| Input | What it captures |
| --- | --- |
| Five flex sensors | How far each finger bends |
| MPU6050 | Acceleration and rotation on three axes |
| Simulated sEMG | A signal representing muscle activity |

One finding is shaping my next tests. Changing the simulated wrist orientation can change the prediction even when the finger positions stay the same. I'm exploring how to separate wrist movement from changes in sensor alignment. So far, testing has used synthetic data and simulation. The next step is to collect labelled recordings from a physical glove.

## Other work

- **Line-following robot** — Designing a single-layer PCB and testing infrared sensing and motor control with an STM32.
- **[Tic-Tac-Toe AI](https://github.com/menewranvidu51-netizen/TicTacToe-AI)** — A Python game that uses minimax to choose moves and alpha-beta pruning to skip branches that cannot affect the decision.

## Tools I use

**Firmware** · C/C++, PlatformIO, STM32CubeIDE  
**Hardware** · ESP32, STM32, EasyEDA, Wokwi  
**Data and modelling** · Python, TensorFlow/Keras, MATLAB, Simulink
