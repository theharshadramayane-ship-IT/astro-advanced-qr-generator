# Advanced QR Code Generator

A high performance, feature rich web application designed to generate customizable QR codes instantly. Built with Astro, Tailwind CSS, and Vanilla JavaScript.


![Astro](https://img.shields.io/badge/Astro-0C1622?style=for-the-badge&logo=astro&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)


## Core Features

- **Live Generation:** The QR code updates in real time as you type. There is no submit button, providing an instant user experience.
- **Color Customization:** Users can fully customize the foreground color of the QR code and the background color.
- **Preset Colors:** Quick access buttons for popular color combinations.
- **Size Selection:** Users can choose from multiple resolution options, from small to extra large.
- **Download as PNG:** A one click download button allows the user to save the high quality QR code directly to their device.
- **Copy to Clipboard:** Users can copy the generated QR code image directly to their clipboard.



### Advanced Features

- **Keyboard Shortcuts:** Support for `Ctrl + S` to quickly download the generated QR code.
- **Toast Notifications:** Beautiful UI feedback for successful actions.
- **PWA Ready:** Includes a manifest file for mobile home screen installation.
- **Error Handling:** The application intelligently handles empty states and checks if the user input exceeds the maximum capacity of a standard QR code.


## Tech Stack

- **Framework:** Astro
- **Styling:** Tailwind CSS
- **Language:** TypeScript

- **QR Engine:** qrcode (NPM package)



## Technical Architecture

This project is built completely on the frontend. No data is sent to a server, which means the generation is instant and completely private.

### How it Works
1. The user types text into the input field or changes a color.
2. An event listener captures the change and triggers the `generateQR()` function.
3. The function uses the `qrcode` library to render a Canvas element.
4. The Canvas is displayed to the user.
5. When the user clicks download, the browser converts the Canvas into a base64 PNG URL and triggers a virtual download link.
6. When the user clicks copy, the Canvas is converted to a Blob and written to the system clipboard using the Clipboard API.



## Project Structure

```text
astro-advanced-qr-generator/
├── public/
│   ├── favicon.svg         # Custom site icon
│   └── manifest.json       # PWA configuration
├── src/
│   ├── layouts/
│   │   └── Layout.astro    # Base HTML shell and SEO configuration
│   ├── pages/
│   │   └── index.astro     # Main application logic, UI, and event listeners
│   └── styles/
│       └── global.css      # Tailwind configuration
└── astro.config.mjs        # Astro configuration




## Getting Started

To run this project locally, follow these steps:

1. Clone the repository:
   ```bash
   git clone https://github.com/theharshadramayane-ship-IT/astro-advanced-qr-generator.git




   Navigate into the project directory:
cd astro-advanced-qr-generator

Install dependencies:
npm install


Start the development server:
npm run dev



## Future Roadmap

- [ ] **Logo Integration:** Allow users to embed a small logo or image in the center of the QR code.
- [ ] **SVG Download:** Add an option to download the QR code as a scalable vector graphic instead of a raster PNG.
- [ ] **History Tracking:** Save a history of previously generated QR codes using LocalStorage.
- [ ] **Error Correction Level:** Allow advanced users to adjust the error correction level of the QR code for better scanning in poor conditions.



## License

Distributed under the MIT License.

---
*Built with extreme attention to detail.*