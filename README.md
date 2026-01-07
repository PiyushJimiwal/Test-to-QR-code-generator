# Text to QR Code Generator

A simple and elegant web application built with Flask that converts any text into a QR code image. Perfect for quickly generating QR codes for URLs, messages, contact information, or any text content.

## Features

- 🎨 Clean and responsive user interface using Bootstrap 5
- ⚡ Fast QR code generation
- 📱 Mobile-friendly design
- 💾 Instant download of generated QR codes
- 🚀 Easy to deploy and use

## Technologies Used

- **Flask**: Python web framework for backend
- **qrcode**: Python library for QR code generation
- **Bootstrap 5**: Frontend styling and responsive design

## Prerequisites

Before running this application, make sure you have:

- Python 3.6 or higher installed
- pip (Python package manager)

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd "text to QR code generator"
```

2. Install the required dependencies:
```bash
pip install flask qrcode[pil]
```

## Usage

1. Start the Flask application:
```bash
python app.py
```

2. Open your web browser and navigate to:
```
http://127.0.0.1:5000/
```

3. Enter your text in the input field and click "Submit"

4. The QR code image will be generated and downloaded automatically

## Project Structure

```
text to QR code generator/
│
├── app.py                 # Main Flask application
├── templates/
│   └── index.html        # HTML template for the web interface
└── README.md             # Project documentation
```

## How It Works

1. The user enters text in the web form
2. Flask receives the POST request with the text data
3. The `qrcode` library generates a QR code from the text
4. The QR code is saved as a PNG image
5. The image is sent back to the user's browser for download

## Dependencies

- Flask
- qrcode[pil]

## Screenshots

The application features a clean, centered interface with:
- A text input field for entering your content
- A submit button to generate the QR code
- Automatic download of the generated QR code image

## Future Enhancements

Potential improvements for this project:
- Add customization options (size, color, error correction level)
- Support for batch QR code generation
- QR code history/gallery
- Custom naming for downloaded files
- Support for different output formats (SVG, PDF)

## Contributing

Contributions are welcome! Feel free to:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is open source and available under the MIT License.

## Contact

For questions or suggestions, please open an issue in the repository.

---

Made with ❤️ using Flask and Python
