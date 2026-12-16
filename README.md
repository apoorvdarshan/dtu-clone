# DTU, reimagined in cyberpunk

An unofficial redesign of the Delhi Technological University homepage. Browse campus photos and notices against a moving network of glowing nodes, or open Mission Control to see the sci-fi dashboard.

**[Try the live demo](https://dtu-clone.apoorvdarshan.com)** · [Source code](https://github.com/apoorvdarshan/dtu-clone)

https://github.com/user-attachments/assets/899672a5-af60-4cb5-96c4-690bf63f9a88

## Explore the page

| Try this | What to look for |
| --- | --- |
| Press ← or → | Move between campus photos, including the 2024 convocation. |
| Select **Notices**, **Events**, or **1st Year Notices** | Switch the list in the Information Hub without leaving the page. |
| Click the **CTRL** gear | Open or close Mission Control. |

This is a design demo. The notices are sample content, search is simulated, and the AI Assistant picks from scripted replies. The neural network, quantum field, and biometric scans are visual effects. Voice input requires a browser with `webkitSpeechRecognition` support and microphone permission.

## Run locally

With Git and Python 3 installed:

```sh
git clone https://github.com/apoorvdarshan/dtu-clone.git
cd dtu-clone
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000/ and press Ctrl+C in the terminal when you're done. You can also open `index.html` directly. There's no build step. Keep an internet connection for the libraries loaded from CDNs, including GSAP, Three.js, and particles.js.

## Customize the design

- **Palette:** In [style.css](style.css), change `--primary-color` (cyan) and `--secondary-color` (pink) under `:root`. The gradient definitions below them have their own color stops.
- **Campus content:** Start with the markup in [index.html](index.html). The slideshow and Information Hub data live in `initializeSlider()` and `initializeTabs()` in [app.js](app.js).
- **Background:** Explore the canvas animation in [neural-network.js](neural-network.js) and the particle settings in [particles-config.js](particles-config.js).

## Author and license

© 2025 Apoorv Darshan · [MIT License](LICENSE)

[GitHub](https://github.com/apoorvdarshan) · [X](https://x.com/apoorvdarshan) · [LinkedIn](https://www.linkedin.com/in/apoorvdarshan/) · [YouTube](https://www.youtube.com/@apoorvdarshan) · [Instagram](https://www.instagram.com/apoorvxi)
