# Soft Robotic Gripper (Fin Ray Mechanism)

This project presents a **bio-inspired soft robotic gripper** capable of safely handling objects of varying shapes and fragility. The system is based on the **Fin Ray mechanism**, enabling adaptive gripping, and is integrated with a **360° pan-tilt robotic arm** for flexible motion.

Additionally, the system incorporates **closed-loop control using encoder feedback** and **IoT-based wireless control via ESP32 and Blynk**, making it a complete mechatronics solution.

---

## Key Concept
The gripper uses the **Fin Ray effect**, inspired by fish fins. Unlike rigid grippers, the flexible fingers bend *towards* the object when force is applied, allowing them to wrap around objects and distribute pressure evenly.

---

##  Components Used
- ESP32 Microcontroller  
- TPU (Flexible Filament) – Soft fingers  
- PLA & ABS – Structural components  
- Micro N20 Geared Motor with Encoder  
- MG996R Servo Motors (Pan-Tilt Mechanism)  
- TB6612FNG Motor Driver  
- Buck Converter (XL4015)  
- 3D Printed Parts  

---

## Working Principle
- ESP32 generates control signals for motors and servos  
- N20 motor drives a worm gear mechanism  
- Rotational motion → converted into linear motion → actuates gripper  
- Flexible TPU fingers adapt to object shape (Fin Ray effect)  
- Servo motors enable **360° pan-tilt movement**  
- System performs pick-and-place operations  

---

##  Control System & Code

### Key Features
- Closed-loop control using encoder feedback  
- Position-based gripping (not just open/close)  
- PWM motor control for smooth motion  
- Real-time wireless control via Blynk  
- Interrupt-based encoder tracking  

### Control Logic
- Encoder continuously tracks gripper position  
- Target position is set via Blynk interface  
- Error = Target − Current Position  
- Motor direction and speed adjust accordingly  
- Motor braking is applied for precise stopping  

### Blynk Controls
- **V0:** Base rotation (Pan)  
- **V1:** Arm tilt  
- **V2:** Gripper open/close  

---

## Features
- Adaptive gripping using soft robotics  
- Safe handling of fragile and irregular objects  
- IoT-enabled wireless control  
- Closed-loop feedback system for precision  
- Integrated mechanical + electronic design  

---

## Results
- Successful pick-and-place operations  
- Smooth and stable gripping performance  
- Accurate position control using encoder feedback  
- Reliable system integration  

---

##  Project Type
Group Project 

