# Open Rocket Computer (ORC)

## Description (English)
The **Open Rocket Computer (ORC)** is a modular embedded computer project for model rockets, developed based on the **AUTOSAR architecture**.  
Its goal is to provide an open, reusable, and extensible platform for flight control, data acquisition, tracking, and telemetry transmission.

---

## Objectives
- Implement a **modular embedded software core** for aerospace applications.  
- Integrate **Thrust Vector Control (TVC)** using IMU, PWM, and PID.  
- Perform **environmental data acquisition** (altitude, pressure, GPS, compass).  
- Provide **real-time telemetry** and calibration modes.  
- Ensure **reusability and scalability** across different experimental projects.  

---

## Features
### Flight Control
- **TVC (Thrust Vector Control):**  
  - IMU data acquisition (accelerometer + gyroscope).  
  - PID control applied to actuators via PWM.  

### Sensing
- **Altitude and pressure** via barometric sensors.  
- **GPS** for geolocation.  
- **Digital compass** for orientation.  

### Interface and Monitoring
- Status and calibration LEDs.  
- Configurable calibration modes.  

### Communication
- Real-time telemetry transmission.  
- Modular structure for multiple communication protocols.  

---


---

## Vision
The **ORC** aims to be a reference platform for embedded systems in model rockets, enabling developers and enthusiasts to adapt and expand modules according to their needs.  
Its **AUTOSAR-based modularity** ensures scalability and reusability across different aerospace experimental projects.

---

## License
This project is distributed under the **GNU 3.0**, allowing free use, modification, and distribution, provided that credits to the authors are maintained.

---

########################################################

# PT-BR Open Rocket Computer (ORC)

## Descrição (Português Brasileiro)
O **Open Rocket Computer (ORC)** é um projeto de computador embarcado modular para foguetes modelo, desenvolvido com base na **arquitetura AUTOSAR**.  
O objetivo é fornecer uma plataforma aberta, reutilizável e extensível para controle de voo, aquisição de dados, rastreamento e transmissão de telemetria.

---

## Objetivos
- Implementar um **núcleo modular** de software embarcado para aplicações aeroespaciais.  
- Integrar **controle vetorial de empuxo (TVC)** utilizando IMU, PWM e PID.  
- Realizar **aquisição de dados ambientais** (altitude, pressão, GPS, bússola).  
- Disponibilizar **telemetria em tempo real** e modos de calibração.  
- Garantir **reutilização e escalabilidade** em diferentes projetos experimentais.  

---

## Funcionalidades
### Controle de voo
- **TVC (Thrust Vector Control):**  
  - Leitura de IMU (acelerômetro + giroscópio).  
  - Controle PID aplicado a atuadores via PWM.  

### Sensoriamento
- **Altitude e pressão** via sensores barométricos.  
- **GPS** para localização geográfica.  
- **Bússola digital** para orientação.  

### Interface e monitoramento
- LEDs de status e calibração.  
- Modos de calibração configuráveis.  

### Comunicação
- Transmissão de telemetria em tempo real.  
- Estrutura modular para diferentes protocolos de comunicação.  

---

## Visão
O **ORC** busca ser uma referência em sistemas embarcados para foguetes modelo, permitindo que desenvolvedores e entusiastas adaptem e expandam módulos conforme suas necessidades.  
A modularidade baseada em **AUTOSAR** garante escalabilidade e reutilização em diferentes projetos aeroespaciais experimentais.

---

## Licença
Este projeto é distribuído sob a licença **GNU 3.0**, permitindo uso, modificação e distribuição livre, desde que mantidos os créditos aos autores.
