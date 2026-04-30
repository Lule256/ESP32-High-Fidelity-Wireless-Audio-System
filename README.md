​🔊 AURA 1: High-Fidelity ESP32 Wireless Audio System
​📌 Project Overview
​AURA 1 is a custom-engineered, portable wireless speaker system powered by an ESP32. Unlike standard Bluetooth speakers, AURA 1 features a fully digital signal path using the I2S protocol, custom Biquad DSP filters, and a dedicated OTA (Over-The-Air) firmware update system.  
​The firmware is fine-tuned to eliminate the common "RF hiss" and "pop" noises associated with high-power Class D amplifiers by implementing hardware-level noise filtering and precise mute timing.  
​🛠️ Hardware Architecture
​The system is designed for high efficiency and signal purity:
​Microcontroller: ESP32 (Dual-core).  
​DAC: PCM5102 (I2S Interface) — provides superior dynamic range over internal DACs.  
​Noise Mitigation: 100nF ceramic hardware filters on all button inputs to suppress EMI/RF noise from the amplifier.  
​Mute Control: Dedicated PCM_XSMT hardware mute pin logic to prevent "pops" during startup and shutdown.  

​🚀 Advanced Firmware Features

​1. Dynamic Loudness & DSP Engine
The system includes a custom-built Biquad Filter engine. It features Dynamic Loudness Compensation, which automatically reduces bass boost as the volume increases to prevent speaker distortion at high levels.  
Modes: DSP Off, Warm, Punchy, and Deep.  
Processing: Real-time low-shelf and peaking EQ filters applied directly to the I2S stream.  
2. High-Stability Input Handling
To handle the high-noise environment of an amplifier, the firmware uses a custom Stable-Pin Debounce Struct.  
Stability Timer: Requires 50ms of continuous signal before confirming a press.  
Multi-Tap Logic: Supports single, double, and triple taps for Play/Pause, Next, and Previous track controls.  
Volume Auto-Repeat: Continuous hold on volume buttons triggers an auto-repeat every
140ms after an initial 600ms delay.  
​3. Integrated OTA Update System
​AURA 1 can be updated wirelessly via an integrated access point and web server.  
​AP Mode: The speaker broadcasts its own WiFi network (AURA1-OTA).  
​Web Portal: Hosts a dedicated web server at 192.168.4.1 where a user can upload a new .bin firmware file directly from a browser.  
​4. Smart Power & Visuals
​Idle Timeout: Automatically enters deep sleep after 15 minutes of inactivity to preserve battery.  
​Breathing LED: Features a PWM-based "breathing" status LED to indicate connection states. 
 
​🏗️ Technical Pin Mapping

Function ESP32 Pin Component
I2S BCLK 21 PCM5102
I2S DOUT 19 PCM5102
I2S LRC 18 PCM5102
Mute (XSMT) 22 PCM5102
Play/Pause 25 Button
Volume Up 12 Button
Volume Down 14 Button

🛡️ License & Privacy

The source code for AURA 1 is maintained in a private repository. This documentation is provided for architectural review and demonstrates advanced implementation of Bluetooth A2DP Sink, I2S Digital Audio, and Embedded Web Servers.