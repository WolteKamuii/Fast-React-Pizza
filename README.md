# Pizza Menu

A responsive React application showcasing an interactive pizza restaurant menu. Display available pizzas with detailed information including ingredients, pricing, and availability status.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Getting Started](#getting-started)
- [Available Scripts](#available-scripts)
- [Development](#development)
- [Building for Production](#building-for-production)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

Pizza Menu is a modern, interactive React application designed to display a restaurant's pizza offerings. The application features a clean, user-friendly interface that showcases various pizza options with comprehensive details like ingredients, prices, and stock availability.

---

## ✨ Features

- **Dynamic Pizza Catalog**: Display an extensive menu of pizzas with customizable data structure
- **Product Information**: Each pizza includes name, ingredients, price, and image
- **Inventory Management**: Visual indicators for out-of-stock items (soldOut status)
- **Responsive Design**: Optimized layout for desktop, tablet, and mobile devices
- **Modern UI/UX**: Clean and intuitive interface for enhanced user experience
- **Easy Customization**: Simple data structure for adding or removing menu items

---

## 🛠️ Tech Stack

| Technology | Version | Purpose |
|-----------|---------|---------|
| React | ^19.2.3 | UI library and core framework |
| React DOM | ^19.2.3 | React rendering to DOM |
| Create React App | 5.0.1 | Project scaffolding and build tools |
| Testing Library | ^16.3.1 | Component testing framework |
| CSS3 | - | Styling and responsive design |
| JavaScript (ES6+) | - | Application logic |

---

## 📁 Project Structure

```
pizza-menu/
├── public/
│   ├── index.html              # Main HTML file
│   ├── manifest.json           # PWA manifest configuration
│   ├── robots.txt              # SEO robots file
│   └── pizzas/                 # Pizza image assets
│       ├── focaccia.jpg
│       ├── margherita.jpg
│       ├── spinaci.jpg
│       ├── funghi.jpg
│       ├── salamino.jpg
│       └── prosciutto.jpg
├── src/
│   ├── index.js                # React entry point
│   ├── index.css               # Global styles
│   └── App.js                  # Main application component
├── package.json                # Project dependencies and scripts
└── README.md                   # This file
```

---

## 💻 Installation

### Prerequisites

- **Node.js**: v14.0.0 or higher
- **npm**: v6.0.0 or higher (comes with Node.js)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/pizza-menu.git
   cd pizza-menu
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Verify installation**
   ```bash
   npm --version
   node --version
   ```

---

## 🚀 Getting Started

### Start Development Server

```bash
npm start
```

- Opens the application at [http://localhost:3000](http://localhost:3000)
- The page automatically reloads when you make changes
- Lint errors will appear in the console

### Build for Production

```bash
npm run build
```

- Creates an optimized production build in the `build/` folder
- Bundles React in production mode
- Filenames include hashes for cache busting
- Ready for deployment

### Run Tests

```bash
npm test
```

- Launches the test runner in interactive watch mode
- Re-runs tests when files change
- Useful for test-driven development

---

## 📜 Available Scripts

In the project directory, you can run the following scripts:

### Development

| Command | Description |
|---------|-------------|
| `npm start` | Runs the app in development mode with hot reload |
| `npm test` | Launches the test runner in watch mode |

### Production

| Command | Description |
|---------|-------------|
| `npm run build` | Creates an optimized production build |
| `npm run eject` | Exposes all build configuration (⚠️ one-way operation) |

---

## 🔧 Development

### Code Organization

- **src/index.js**: Contains pizza data structure and root component rendering
- **src/index.css**: Global styles and layout definitions
- **public/pizzas/**: Image assets for menu items

### Adding New Pizza Items

Edit [src/index.js](src/index.js) and add to the `pizzaData` array:

```javascript
{
  name: "Pizza Name",
  ingredients: "Ingredient 1, Ingredient 2, etc.",
  price: 12,
  photoName: "pizzas/image.jpg",
  soldOut: false,
}
```

### Styling

Modify [src/index.css](src/index.css) to customize the appearance. The application uses standard CSS for styling with support for responsive design patterns.

---

## 🏗️ Building for Production

The production build process:

1. Minifies JavaScript code
2. Optimizes CSS and images
3. Generates hashed filenames for cache busting
4. Creates a `build/` directory ready for deployment

```bash
npm run build
```

Once built, the `build/` directory contains all static files ready to be served on any hosting platform.

### Deployment Options

- **Vercel**: Connect your GitHub repository for automatic deployments
- **Netlify**: Drag and drop the `build/` folder for instant deployment
- **GitHub Pages**: Use `gh-pages` package for automatic deployment
- **Traditional Hosting**: Upload the `build/` folder contents to your web server

---

## 📝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🔗 Useful Resources

- [React Documentation](https://react.dev)
- [Create React App Documentation](https://create-react-app.dev)
- [MDN Web Docs - CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [MDN Web Docs - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

---

## 📧 Support

For issues, feature requests, or questions, please open an issue on GitHub or contact the maintainers.

---

**Last Updated**: January 2026 | **Version**: 0.1.0
