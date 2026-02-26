# QR Code and Barcode Generator & Scanner App

This application allows users to generate QR codes and barcodes from user input and scan them using a webcam. It is built using **Kivy** for the GUI, **qrcode** and **python-barcode** for code generation, and **OpenCV** along with **pyzbar** for scanning.

---

## Features

* **QR Code Generation**: Input text, numbers, or links and generate a QR code.
* **Barcode Generation**: Input a 12-digit number to generate an EAN-13 barcode.
* **Scanning**: Scan QR codes or barcodes in real-time using the webcam.
* Display scanned content and highlight the code on the screen.

---

## Installation

1. Clone or download this repository.
2. Install the required Python packages:

```bash
pip install kivy opencv-python qrcode numpy pyzbar python-barcode pillow
```

**Note:** The `pillow` library is required for image handling with Kivy and barcode generation.

---

## Usage

Run the application using Python:

```bash
python app.py
```

* **Generate QR Code**: Enter text, link, or numbers in the first input box and click **"create qrcode"**. The QR code will be saved as `qrcode.png`.
* **Generate Barcode**: Enter a 12-digit number in the second input box and click **"create barcode"**. The barcode will be saved as `barcode.png`.
* **Scan Codes**: Click **"scanning"** to open the webcam. Detected QR codes and barcodes will be displayed on the screen, and their data will be printed in the terminal.

---

## File Structure

```
app.py              # Main application file
qrcode.png          # Generated QR code image (after running)
barcode.png         # Generated barcode image (after running)
```

---

## Libraries Used

* **Kivy** – For building the GUI.
* **qrcode** – To generate QR codes.
* **python-barcode** – To generate EAN-13 barcodes.
* **OpenCV (cv2)** – For webcam access and image display.
* **pyzbar** – To decode QR codes and barcodes.
* **NumPy** – For image processing and drawing polygons.

---

## Notes

* Make sure your webcam is functional for scanning.
* Barcode input must be exactly 12 digits to comply with EAN-13 standard.
* QR code input can be any text, link, or numeric string.

