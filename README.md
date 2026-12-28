# Image to GIF Converter 🐥

A simple Python project that converts multiple images into an animated GIF using the **ImageIO** library.

## About the Project

This project combines multiple PNG images into a single animated GIF. It reads the images, stores them in a list and uses ImageIO to generate a continuously looping animation.

## Features

- Converts multiple PNG images into an animated GIF.
- Uses Python loops to process images.
- Allows control over animation speed.
- Creates an infinitely looping GIF.
- Simple and beginner-friendly implementation.

## Technologies Used

- **Python 3**
- **ImageIO** – For reading images and creating GIFs.
- **Pillow** – Image processing support.

## Project Structure

```text
Image-to-GIF-Converter/
│
├── main.py
├── requirements.txt
├── README.md
├── chicklet1.png
├── chicklet2.png
├── chicklet3.png
└── chicklet4.png
```

## Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/image-to-gif-converter.git
```

**2. Navigate to the project folder**

```bash
cd image-to-gif-converter
```

**3. Install the required libraries**

```bash
pip install -r requirements.txt
```

**4. Run the Python file**

```bash
python main.py
```

## How It Works

1. Imports the ImageIO library.
2. Defines a list containing the names of the input images.
3. Reads each image using a `for` loop.
4. Stores the images in a list.
5. Combines all the images into an animated GIF.
6. Saves the generated GIF as `chick.gif`.

## Output

The program generates an animated GIF named **`chick.gif`**, with each image displayed for 500 milliseconds.

The animation loops continuously.

## Learning Outcomes

Through this project, I explored:

- Python libraries and their applications.
- Working with lists.
- Using `for` loops.
- Reading and processing image files.
- Creating animated GIFs programmatically.

## Author

**Kashvi Jaiswal**

A beginner Python project created to explore image processing and automation using Python.

---
