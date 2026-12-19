# Aadesh Gawai | Portfolio

Personal portfolio website of **Aadesh Gawai**, a firmware engineer working on industrial IoT gateways with Embedded Linux, C and C++.

**Live site:** https://aadeshgawai.github.io

## About me

I have 3.6 years of experience building gateway firmware that moves data from industrial PLCs to the cloud, and supporting those gateways at live sites.

- **Data acquisition:** TCP/IP socket communication with PLCs in C and C++
- **Edge validation:** parsing and integrity checks that cut malformed and dropped packets
- **Messaging and cloud:** MQTT (Mosquitto) internally and the Azure SDK (C++) for telemetry
- **Monitoring and support:** a gateway health monitor, remote diagnostics over SSH and OpenVPN, and OTA firmware updates

## What is on the site

- Animated view of how a gateway moves data from a PLC to the cloud
- Work experience
- Projects with links to their repositories
- Skills, education and contact details
- Resume download

## Built with

- Plain HTML, CSS and JavaScript in a single `index.html` file
- Canvas API for the packet-flow animation
- Google Fonts: Space Grotesk, Inter and JetBrains Mono
- Hosted for free on GitHub Pages

There is no build step and there are no dependencies.

## Project structure

```text
.
├── index.html                 # The whole website
├── Aadesh_Gawai_Resume.pdf    # Resume linked from the site
├── og.png                     # Preview image for shared links
└── README.md                  # This file
```

## Run it locally

1. Clone the repository:
   ```bash
   git clone https://github.com/AadeshGawai/AadeshGawai.github.io.git
   cd AadeshGawai.github.io
   ```
2. Open `index.html` in your browser, or serve it locally:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit http://localhost:8000.

## Deploy your own copy

1. Create a public repository named `YOUR-USERNAME.github.io`.
2. Upload `index.html` and the other files to it.
3. Open **Settings → Pages**, set the source to **Deploy from a branch**, choose `main` and `/ (root)`, and save.
4. Your site will be live at `https://YOUR-USERNAME.github.io` within a few minutes.

If you reuse this design, please replace the content with your own details.

## Featured projects

- [Virtual PLC simulator](https://github.com/AadeshGawai/virtual-plc-simulators): Python simulator that mimics PLC behavior without hardware
- [RFID identification system](https://github.com/AadeshGawai/rfidbased-system-8051): 8051 microcontroller project with UART, LCD, keypad and I2C EEPROM
- [Voice assistant prototype](https://github.com/AadeshGawai/voicebridge_prototype): voice interaction using ChatGPT and Gemini APIs

## Contact

- Email: aadeshgawai257@gmail.com
- LinkedIn: https://linkedin.com/in/aadeshgawai
- GitHub: https://github.com/AadeshGawai
