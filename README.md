# Creative Studio

This is the code for the Creative Studio static site, a modern, responsive landing page for a creative agency.

- [GitHub Repository](https://github.com/ramanak003/creative-studio)

## Features
- **Responsive Design**: Looks great on desktop, tablet, and mobile devices.
- **Modern UI Elements**: Smooth gradients, hover effects, and modern typography.
- **Vite Setup**: Fast local development server and optimized production build.
- **Interactive Navigation**: Mobile-accessible off-canvas menu.

## 🛠️ Tech Stack
- **HTML5**: Semantic markup structuring.
- **CSS3**: Custom vanilla CSS for all styling and animations.
- **Vite**: Modern frontend build tool for lightning-fast development.
- **FontAwesome**: Icons for UI elements and social media links.

## 📁 Project Structure
```text
creative-studio/
├── index.html        # Main landing page
├── about.html        # About Us page
├── contact.html      # Contact page
├── Protfolio.html    # Portfolio showcase
├── Term.html         # Terms and Services
├── style.css         # Global styling and media queries
├── package.json      # Dependencies and scripts (Vite)
└── *.png / *.jpg     # Image assets
```

## Customization
You can easily customize this project to fit your agency:
1. **Colors**: Modify the CSS variables or linear-gradient values in `style.css`.
2. **Text Content**: Directly edit the HTML files (`index.html`, `about.html`, etc.).
3. **Images**: Replace the static files in the root directory while keeping the identical filenames, or update the `src` paths in the HTML.

## Installation

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) installed.

### Setup
Clone the repository and install the dependencies:

```bash
git clone https://github.com/ramanak003/creative-studio.git
cd creative-studio
npm install
```

### Local Development
Start the Vite development server:
```bash
npm run dev
```
The site will be available at `http://localhost:5173`.

## 🚀 Deployment
Since this is a static site processed by Vite, you can easily build it for production.

1. Build the project:
   ```bash
   npm run build
   ```
2. The optimized files will be generated in the `dist` folder.
3. You can deploy this `dist` folder directly to services like Vercel, Netlify, or GitHub Pages.

## 🤝 Contributing
Contributions are always welcome! 

1. Fork the repository.
2. Create your feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a pull request.
