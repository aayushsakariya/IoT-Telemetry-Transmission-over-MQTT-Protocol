# IoT-Telemetry-Transmission-over-MQTT-Protocol
Implement IoT machine-to-machine communication protocols using Python/C++.

# ESP32-Based IoT Sensor Monitoring and Remote Device Control Using MQTT

## 1. Project Overview

This project implements an IoT-based sensor monitoring and remote device control system using an ESP32 microcontroller and the MQTT communication protocol.

The ESP32 connects to a virtual Wi-Fi network, collects sensor readings, and publishes structured JSON telemetry packets to an MQTT broker. It also subscribes to a control topic to receive remote commands for switching an LED or relay ON and OFF.

Real-time MQTT communication is monitored and verified using MQTT Explorer.

## 2. Objectives

- Establish Wi-Fi connectivity using a simulated ESP32 device.
- Publish sensor readings in structured JSON format.
- Communicate with a public or private MQTT broker.
- Subscribe to MQTT topics for receiving remote control commands.
- Control an LED or relay remotely through MQTT messages.
- Verify real-time communication using MQTT Explorer.

## 3. System Architecture

```text
          Virtual Wi-Fi Network
                   |
                   v
             ESP32 Device
                   |
          +--------+--------+
          |                 |
          v                 v
    Sensor Readings    MQTT Subscribe
          |                 |
          v                 v
     JSON Payload      Control Commands
          |                 |
          +--------+--------+
                   |
                   v
               MQTT Broker
              (HiveMQ / Mosquitto)
                   |
                   v
              MQTT Explorer
           Monitoring & Testing
```

## 4. Hardware and Software Requirements

### Hardware
- ESP32 Development Board
- LED or Relay Module
- Sensors (as required by the implementation)
- Connecting wires (if using physical hardware)

### Software and Tools
- Wokwi Simulator
- Arduino IDE / PlatformIO
- MQTT Broker (HiveMQ / Mosquitto)
- MQTT Explorer
- PubSubClient MQTT Library
- Wi-Fi Library for ESP32

## 5. MQTT Communication

The ESP32 communicates with the MQTT broker using publish and subscribe mechanisms.

### MQTT Topics

| Topic | Direction | Purpose |
|---|---|---|
| `esp32/sensor/data` | Publish | Send sensor telemetry |
| `esp32/device/status` | Publish | Report device status |
| `esp32/control/led` | Subscribe | Receive LED commands |

### Example JSON Telemetry

```json
{
  "device_id": "ESP32_01",
  "temperature": 28.5,
  "humidity": 65.2,
  "led_status": "OFF"
}
```

### Example Remote Control Commands

Turn LED ON:

{
  "led": "ON"
}

Turn LED OFF:

{
  "led": "OFF"
}

## 6. Implementation Methodology

1. **Wi-Fi Connectivity:** Configure the simulated ESP32 to connect to the virtual Wi-Fi network.
2. **MQTT Connection:** Establish communication between ESP32 and the selected MQTT broker.
3. **Sensor Data Acquisition:** Read sensor values and convert them into structured JSON telemetry packets.
4. **Data Publishing:** Publish sensor readings periodically to the designated MQTT topic.
5. **Remote Device Control:** Subscribe to the control topic and process incoming commands to toggle the LED or relay.
6. **Real-Time Verification:** Connect MQTT Explorer to the same broker to monitor published messages and send control commands.

## 7. Testing and Validation

The system can be tested using MQTT Explorer.

- Verify successful ESP32 Wi-Fi connection.
- Check MQTT broker connectivity.
- Monitor incoming JSON sensor telemetry.
- Publish ON/OFF commands through MQTT Explorer.
- Verify the LED or relay responds to remote commands.
- Confirm that device status updates are published correctly.

## 8. Expected Results

- Successful connection between ESP32 and virtual Wi-Fi.
- Continuous transmission of sensor telemetry to the MQTT broker.
- Real-time monitoring of structured JSON messages.
- Successful remote LED/relay control using MQTT commands.
- Reliable bidirectional communication between ESP32 and MQTT Explorer.

## 9. Future Enhancements

- Integrate a web-based IoT dashboard.
- Add multiple sensors and actuators.
- Implement MQTT authentication and TLS encryption.
- Store sensor data in a cloud database.
- Add automated alerts based on sensor thresholds.

## 10. Applications

- Smart Home Automation
- Industrial IoT Monitoring
- Remote Equipment Control
- Environmental Monitoring
- Wireless Sensor Networks

## 11. Author

**Aayush Sakariya**

Robotics and Automation Engineering

---

**Project Type:** Internet of Things (IoT)  
**Microcontroller:** ESP32  
**Communication Protocol:** MQTT  
**Simulation Platform:** Wokwi  
**MQTT Testing Tool:** MQTT Explorer
