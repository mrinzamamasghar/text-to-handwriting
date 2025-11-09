# Text to Handwriting

A web application that converts text into images that look like handwriting. Perfect for creating realistic-looking handwritten assignments, notes, or documents.

## Features

- Convert text to handwriting-style images
- Multiple handwriting font options
- Customizable ink colors, font sizes, and spacing
- Paper margin and line options
- Dark/light mode toggle
- Download generated images
- PDF export functionality
- Custom font upload support
- Background paper image upload

## Quick Start

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/mrinzamamasghar/text-to-handwriting.git
cd text-to-handwriting
```

2. Install dependencies:
```bash
npm install
```

### Running the Application

Start the development server:
```bash
npm run dev
```

The application will be available at `http://localhost:3000` (or the port specified by the serve package).

### Other Useful Commands

- **Format code**: `npm run format`
- **Run ESLint**: `npm run eslint`
- **Run tests**: `npm test`
- **Open Cypress testing**: `npm run cy`

## Usage

1. Open the application in your browser
2. Type or paste your text in the input area
3. Customize the handwriting style using the options:
   - Select handwriting font
   - Adjust font size, ink color, and spacing
   - Configure paper margins and lines
   - Upload custom fonts or background images
4. Click "Generate Image" to create your handwriting
5. Download individual images or export all as PDF

## Project Structure

```
text-to-handwriting/
├── css/                 # Stylesheets
│   ├── index.css       # Main styles
│   └── features.css    # Additional features styling
├── fonts/              # Custom fonts
├── images/             # Application images and icons
├── js/                 # JavaScript modules
│   ├── app.mjs         # Main application logic
│   ├── generate-images.mjs # Image generation logic
│   └── utils/          # Utility functions
│       ├── draw.mjs    # Drawing functionality
│       ├── generate-utils.mjs # Generation utilities
│       └── helpers.mjs # Helper functions
├── tests/              # Test files
├── index.html          # Main HTML file
├── package.json        # Project dependencies and scripts
└── README.md          # This file
```

## Technologies Used

- **Frontend**: Vanilla JavaScript (ES6+ modules)
- **Styling**: CSS3 with custom properties
- **Image Generation**: html2canvas library
- **PDF Export**: jsPDF
- **Testing**: Cypress
- **Code Quality**: ESLint, Prettier
- **Development Server**: serve

## Browser Support

This application works in modern browsers that support:
- ES6 modules
- CSS Custom Properties
- Canvas API
- File API

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a pull request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Author

**Inzamam Asghar**  
- GitHub: [@mrinzamamasghar](https://github.com/mrinzamamasghar)
- Portfolio: [https://inzamamasghar-portfolio.vercel.app/](https://inzamamasghar-portfolio.vercel.app/)

## Acknowledgments

- Google Fonts for handwriting font options
- html2canvas library for image generation
- jsPDF for PDF export functionality
