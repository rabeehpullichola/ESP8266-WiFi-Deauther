# ESP8266 WiFi Deauther - Educational Project

> **⚠️ LEGAL WARNING ⚠️**
> 
> This project is for **EDUCATIONAL PURPOSES ONLY**. Using this tool to attack networks you do not own or have explicit written authorization to test is **ILLEGAL** and may result in criminal prosecution.
>
> **USE ONLY ON YOUR OWN NETWORKS OR WITH WRITTEN AUTHORIZATION.**

## What is this?

An ESP8266-based WiFi deauthentication tool designed to help you understand WiFi security vulnerabilities and test your own network's resilience. This project demonstrates how deauthentication attacks work in the 802.11 protocol.

## Educational Purpose

This tool teaches:
- How WiFi deauthentication frames work
- 802.11 protocol vulnerabilities
- Why WPA3 and management frame protection (MFP) are important
- Network security testing methodologies
- Embedded systems programming with ESP8266

## Features

- 📡 **WiFi Network Scanner** - Discover nearby networks
- 🎯 **Target Selection** - Choose specific networks to test
- 🚀 **Deauth Attack** - Send deauthentication frames
- 🌐 **Web Interface** - Easy-to-use control panel
- 📊 **Real-time Status** - Monitor attack progress
- 🔄 **Channel Hopping** - Scan across all WiFi channels

## Hardware Requirements

### Supported ESP8266 Boards:
- NodeMCU v2/v3
- Wemos D1 Mini
- ESP-12E/F modules
- Any ESP8266-based board

### Recommended:
- **NodeMCU v2** - Best for beginners (built-in USB, voltage regulator)
- **Wemos D1 Mini** - Compact option

## Software Requirements

- [PlatformIO](https://platformio.org/) (recommended) or Arduino IDE
- USB drivers for your ESP8266 board (CH340/CP2102)

## Installation

### Using PlatformIO (Recommended)

1. **Install PlatformIO**
   ```bash
   # Install PlatformIO Core
   pip install platformio
   ```

2. **Clone/Download this project**
   ```bash
   cd esp8266-deauther
   ```

3. **Build and Upload**
   ```bash
   # Build the project
   pio run
   
   # Upload to ESP8266
   pio run --target upload
   
   # Monitor serial output
   pio device monitor
   ```

### Using Arduino IDE

1. Install ESP8266 board support:
   - File → Preferences → Additional Board Manager URLs
   - Add: `http://arduino.esp8266.com/stable/package_esp8266com_index.json`
   - Tools → Board → Boards Manager → Search "ESP8266" → Install

2. Install required libraries:
   - ESP8266WiFi (included with board)
   - ESP8266WebServer (included with board)

3. Open `src/main.cpp` in Arduino IDE

4. Select your board:
   - Tools → Board → ESP8266 Boards → NodeMCU 1.0

5. Upload the code

## Usage

### 1. Power On ESP8266

After uploading, the ESP8266 will create a WiFi access point.

### 2. Connect to the AP

- **SSID**: `ESP8266-Deauther`
- **Password**: `deauther123`

### 3. Access Web Interface

Open your browser and navigate to:
```
http://192.168.4.1
```

### 4. Scan for Networks

Click **"Scan Networks"** to discover nearby WiFi networks.

### 5. Select Target

Click on a network in the list to select it as the target.

### 6. Start Attack

⚠️ **ONLY on networks you own!**

Click **"Start Attack"** to begin sending deauthentication frames.

### 7. Stop Attack

Click **"Stop Attack"** to halt the deauthentication.

## How It Works

### Deauthentication Attack

1. **802.11 Management Frames**: WiFi uses management frames for network operations
2. **Deauth Frames**: Special frames that tell clients to disconnect
3. **Spoofing**: The ESP8266 sends deauth frames pretending to be the router
4. **Result**: Clients disconnect from the network

### Why This Works

- **No Encryption**: Management frames are unencrypted in WPA/WPA2
- **No Authentication**: Devices trust management frames by default
- **Protocol Flaw**: Inherent vulnerability in 802.11 standard

### Protection Against This Attack

- **WPA3**: Includes Protected Management Frames (PMF)
- **802.11w**: Management Frame Protection
- **Network Monitoring**: Detect deauth attacks with IDS/IPS

## Technical Details

### Packet Structure

The deauth frame consists of:
```
Frame Control (2 bytes)
Duration (2 bytes)
Destination MAC (6 bytes) - Client or broadcast
Source MAC (6 bytes) - AP BSSID
BSSID (6 bytes) - AP BSSID
Sequence Number (2 bytes)
Reason Code (2 bytes) - Why disconnecting
```

### Attack Parameters

- **Reason Code**: 0x08 (Class 3 frame from non-associated STA)
- **Target**: Broadcast (FF:FF:FF:FF:FF:FF) or specific client
- **Channel**: Must match target network's channel

## Serial Monitor Output

Connect via serial (115200 baud) to see debug information:
```
ESP8266 Deauther Started
AP IP: 192.168.4.1
Scanning networks...
Found 12 networks
Attack started on: TargetNetwork
Packets sent: 1000
Attack stopped
```

## LED Indicators

- **Solid**: Normal operation
- **Blinking**: Attack in progress
- **Off**: Device off or error

## Troubleshooting

### Can't Connect to AP
- Ensure ESP8266 is powered on
- Check SSID: "ESP8266-Deauther"
- Try forgetting network and reconnecting

### Upload Fails
- Check USB cable (must support data)
- Install correct drivers (CH340/CP2102)
- Try different USB port
- Press FLASH button during upload (some boards)

### Attack Not Working
- Ensure target is on same channel
- Check target network is selected
- Some devices have deauth protection
- WPA3 networks are protected

### Web Interface Won't Load
- Verify connected to ESP8266 AP
- Try http://192.168.4.1 (not https)
- Clear browser cache
- Try different browser

## Legal Use Cases

### ✅ Legitimate Uses:
1. **Testing your home network** - Verify your network's security
2. **Educational lab** - Learning WiFi security in controlled environment
3. **Authorized pen testing** - With written permission from network owner
4. **Security research** - Academic or professional research

### ❌ Illegal Uses:
1. Attacking public WiFi (coffee shops, airports, etc.)
2. Disrupting neighbor's networks
3. Interfering with business networks
4. Any unauthorized network disruption

## Disclaimer

**BY USING THIS SOFTWARE, YOU ACKNOWLEDGE:**

- You understand this is for educational purposes only
- You will only use this on networks you own or have authorization to test
- You accept full legal responsibility for your actions
- The authors are not liable for any misuse or damage
- Unauthorized use may be illegal in your jurisdiction

**USE AT YOUR OWN RISK. YOU HAVE BEEN WARNED.**

## Contributing

This is an educational project. Contributions that improve:
- Code quality and documentation
- Educational value
- Legal warnings and safety
- User interface

are welcome.

## Resources

### Learn More About WiFi Security:
- [802.11 Standard](https://standards.ieee.org/standard/802_11-2020.html)
- [WiFi Alliance - WPA3](https://www.wi-fi.org/discover-wi-fi/security)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

### ESP8266 Development:
- [ESP8266 Arduino Core](https://github.com/esp8266/Arduino)
- [PlatformIO Documentation](https://docs.platformio.org/)

## License

See [LICENSE](LICENSE) file for full legal disclaimer.

---

**Remember: With great power comes great responsibility. Use this knowledge ethically and legally.**
