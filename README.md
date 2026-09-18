# Radio Audio Visualizer

A desktop application that generates a real-time, circular audio visualization from a live radio stream. Built using Electron and the HTML5 Canvas API.

## Overview

This project demonstrates how to capture live streaming audio data and translate it into a dynamic, hardware-accelerated visual output. It uses the Web Audio API to perform Fast Fourier Transform (FFT) analysis on the incoming audio stream, mapping frequency data to a rotating circular bar graph rendered on a native HTML5 Canvas.

The application is wrapped in Electron to provide a standalone desktop experience.

## Features

* Real-time audio frequency analysis using the Web Audio API.
* Smooth, 60fps rendering via requestAnimationFrame.
* Responsive canvas layout that scales to the window size.
* Cross-Origin Resource Sharing (CORS) bypass handling within the Electron main process to allow seamless fetching of external radio streams.

## Installation

Ensure you have Node.js and npm installed on your system. 

1. Clone this repository:
   git clone https://github.com/hcovnav/radio-audio-visualizer

2. Navigate into the project directory:
   cd radio-audio-visualizer

3. Install the dependencies:
   npm install electron --save-dev

## Usage

To run the application in development mode:

   npm start

The Electron window will open automatically and begin processing the audio stream.

## Building for Production

To package the application into a standalone executable for your operating system, run:

   npm run build

This utilizes electron-packager to output a compiled version of the app in the project directory.

## Technical Notes

* **CORS and Security:** To successfully fetch and analyze audio data from external streaming servers (which often do not explicitly allow cross-origin requests), this Electron application is configured with `webSecurity: false` in the main process. This is required for the Web Audio API's `createMediaElementSource` to function with the external stream.
* **Stream Configuration:** The default audio source is currently hardcoded in `index.html`. To change the radio station, update the `src` attribute of the `<audio>` tag to point to a different MP3 stream URL.

## License

This project is licensed under the MIT License - see the LICENSE file for details.
