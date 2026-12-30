# CV Chroma Key Studio

![OpenCV](https://img.shields.io/badge/OpenCV-4.8%2B-5C3EE8?logo=opencv&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-00C853?logo=github)](https://tanayprobo.github.io/cv-chroma-key-studio/)

> **Real-time green/blue screen chroma keyer with feathering and procedural virtual backdrops.**

Category: **Computational Photography & Geometry**

## Features

- HSV screen keying with morphological edge cleanup & soft alpha matte
- Built-in procedural virtual backgrounds (Synthwave grid, Starfield, Gradient)
- Toggle between green and blue screen presets


## Live Web Deployment

Run directly in your browser (webcam, image upload, or built-in animated demo — zero install):

👉 **https://tanayprobo.github.io/cv-chroma-key-studio/**

## Installation

```bash
git clone https://github.com/tanayProbo/cv-chroma-key-studio.git
cd cv-chroma-key-studio
pip install -r requirements.txt
```

## Usage

Run with live webcam:

```bash
python main.py
```

Run with an image or video file:

```bash
python main.py --input path/to/video_or_image
```

Run in built-in synthetic demo mode (no webcam required):

```bash
python main.py --demo --save-frame output.png --max-frames 30
```

## Controls

- `b`: Cycle virtual background
- `k`: Toggle green/blue key
- `q` or `Esc`: Quit
- `s`: Save a snapshot PNG

## Tech Stack

- Python 3
- OpenCV (`cv2`)
- NumPy

## License

MIT © 2026 [tanayProbo](https://github.com/tanayProbo)
