# Minsoo Jeon

> Undergraduate Student, Department of Convergence Electronic Engineering, Hanyang University

### 🔗 **[View Portfolio → jms1005.github.io/portfolio](https://jms1005.github.io/portfolio/)**

## About

I am currently a winter research intern at DGIST ROBIN Lab, exploring how robots can learn manipulation skills from human demonstrations. My research interests include robot learning, robotic manipulation, and embedded systems. I work across both hardware and software, from bare-metal firmware and sensor signal processing up to robot learning.

## Research Interests

- **Robot Learning** — learning manipulation policies from human demonstrations, through imitation learning and reinforcement learning
- **Robotic Manipulation** — contact-rich manipulation, and how a learned policy generalizes to objects and configurations it has not seen during training
- **Physical AI & Embedded Systems** — bare-metal firmware, sensor signal processing, and real-time constraints on resource-limited hardware

## Research Experience

**DGIST — ROBIN Lab**  
*Winter Research Intern | Dec 2026 – Feb 2027*

- Exploring robot learning from human demonstrations
- Studying reinforcement learning and imitation learning for robotic manipulation

## Projects

**[LED PEDD Liquid Optical Analyzer](https://github.com/jms1005/COSS_LED_PEDD_analyzer)**  
*2026 COSS Next-Generation Semiconductor MCU Application Contest*

Identifies liquid samples using the PEDD scheme, in which an LED serves as both emitter and photodetector — four LEDs, no photodiode. Measures the discharge time of a reverse-biased LED with the Analog Comparator and Timer1 input capture to build an R·G·B optical fingerprint, then classifies on-chip in 32-bit integer arithmetic with no floating point.

`ATmega328P` `Bare-metal C` `Analog Comparator` `Timer1 Input Capture` `I²C OLED` `Microchip Studio`

**[knock2fa](https://github.com/jms1005/COSS_KNOCK2FA)**  
*2026 COSS Next-Generation Semiconductor MCU Application Contest*

A two-factor lock that reads something you know (a button sequence) and something you do (a knock rhythm) independently on separate peripherals, unlocking only when both point to the same user. Captures knock timing at 500 ns resolution by wiring the comparator output straight into Timer1 input capture, and compares rhythms as tempo-normalized ratio vectors so the same pattern is recognized even when tapped faster.

`ATmega328P` `Bare-metal C` `Piezo Sensor` `EEPROM` `Two-Factor Auth` `Microchip Studio`

**[GRUTT](https://github.com/gyuwon000921/grutt)**  
*Team project, Techno-Management course*

A gamification platform that turns caring for a houseplant into a game. Responsible for the hardware design and fabrication of the sensor-based smart pot, together with the user platform development.

`Arduino` `Hardware Design` `Gamification` `Team Project`

## Technical Skills

- **Languages** — C, Python, Verilog, Java
- **Embedded & Tools** — AVR / ATmega328P, Arduino, Git

## Contact

- **Email** — jms1005@hanyang.ac.kr
- **GitHub** — [github.com/jms1005](https://github.com/jms1005)
