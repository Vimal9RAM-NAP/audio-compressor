<div align="center">
  <img src="assets/logo-banner6.png" alt="AUDISSOR — Compress, Convert, Amplify" width="100%">
</div>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Web Audio API](https://img.shields.io/badge/Web_Audio_API-000000?style=flat-square&logo=webaudio&logoColor=white)
![LAME.js](https://img.shields.io/badge/LAME.js-MP3_Encoding-10B981?style=flat-square)
![Canvas API](https://img.shields.io/badge/Canvas_API-E34F26?style=flat-square&logo=html5&logoColor=white)
![Browser Based](https://img.shields.io/badge/Browser--Based-4285F4?style=flat-square&logo=googlechrome&logoColor=white)

***AUDISSOR*** *is a browser-based audio compression tool that converts audio files into MP3 format. It provides adjustable bitrate and channel settings, waveform visualization, audio preview, and compression statistics through a clean, responsive interface.*

*The application uses the Web Audio API for audio decoding and LAME.js for MP3 encoding, allowing audio processing directly in the browser.*

## Features

- **Audio Upload** – Select audio files or drag and drop them into the application.
- **Audio Preview** – Preview the original audio directly in the browser.
- **Waveform Visualization** – Display an audio waveform using HTML Canvas.
- **Adjustable Bitrate** – Choose between 64, 96, 128, 192 and 320 kbps.
- **Channel Selection** – Configure MP3 output as mono or stereo.
- **Compression Statistics** – Compare original and compressed file sizes.
- **Savings Calculation** – View the percentage of storage saved.
- **MP3 Export** – Download the compressed audio as an MP3 file.
- **Responsive Interface** – Use the application across different screen sizes.

## Technology Stack

- HTML5
- CSS3
- JavaScript
- Web Audio API
- HTML Canvas API
- LAME.js

## How It Works

1. Upload an audio file using the file picker or drag-and-drop area.
2. The application decodes the audio using the Web Audio API.
3. Preview the audio and inspect its waveform.
4. Select the desired bitrate and output channel configuration.
5. Compress the audio using the LAME.js MP3 encoder.
6. Compare the original and compressed file sizes.
7. Download the resulting MP3 file.

## Supported Input Formats

The application accepts co*mmon audio formats, including:*

- MP3
- WAV
- OGG
- M4A
- FLAC
- AAC

*Actual decoding support depends on the browser's Web Audio API implementation.*

## Running Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Vimal9RAM-NAP/AUDISSOR.git
   ```

2. Navigate to the project directory:

   ```bash
   cd AUDISSOR
   ```

3. Open `index.html` in a modern browser.

*No backend server or installation process is required for the basic application.*

## Project Structure

```text
AUDISSOR/
│
├── index.html
├── layout.css
└── audio-app.js
```

## Libraries and APIs

- **LAME.js** – MP3 encoding.
- **Web Audio API** – Audio decoding and processing.
- **Canvas API** – Waveform rendering.

## License

This project is open source and available under the `MIT License`
