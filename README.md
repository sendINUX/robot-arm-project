# 🤖 Robot Arm Project

## Description
Embedded C project for controlling and programming a robotic arm. The system is built with a modular architecture that integrates low-level drivers and communication protocols commonly used in embedded systems.

This repository not only contains the robotic arm control logic, but also multiple driver implementations and test modules that demonstrate core embedded concepts. These components are directly used in the robot, making the project both a functional system and a practical learning platform.

## Key Features
- Low-level hardware control in C  
- Modular driver-based architecture  
- Serial communication via UART (RS232)  
- I2C communication support  
- Analog signal acquisition (ADC)  
- Timer-based task management  
- LCD interface for user feedback  
- Distance sensing (SRF08 ultrasonic sensor)  

## Project Structure
The project is organized into independent modules, each responsible for a specific hardware feature:

- **ADC1.c/h** → Analog-to-Digital conversion  
- **GPIO.c/h** → Digital input/output control  
- **CN.c/h** → Change notification (interrupts)  
- **INT_TEMP.c/h** → Internal temperature sensor  
- **timers_v2.c/h** → Timer configuration and management  
- **oscilator.c/h** → Clock and oscillator setup  
- **UART2_RS232.c/h** → Serial communication  
- **i2c_funciones.c/h** → I2C communication layer  
- **LCD.c/h** → LCD display control  
- **srf08.c/h** → Ultrasonic distance sensor driver  
- **mensajes.c/h** → Messaging / interface layer  
- **utilidades.c/h** → Helper functions  
- **main.c** → Main application logic  

## Prerequisites

### Tools
- C Compiler (GCC or equivalent)
- Embedded development environment (e.g., MPLAB or similar)

### Knowledge
This project applies fundamental embedded systems concepts, which are also demonstrated through the included modules:

- Interrupts  
- Digital and analog signal handling  
- Timers and scheduling  
- Oscillators and clock configuration  
- UART (RS232) communication  
- I2C protocol  
- LCD interfacing  

## Installation

```bash
git clone https://github.com/sendINUX/robot-arm-project.git
cd robot-arm-project
make
