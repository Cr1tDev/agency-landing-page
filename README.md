# Agency Landing Page

A modern, responsive landing page for a digital agency built with React and Vite. Features smooth animations, dark/light theme toggle, and a clean, professional design.

## 🚀 Features

- **Modern UI/UX**: Clean and professional design with smooth animations
- **Dark/Light Theme**: Toggle between light and dark modes with persistent theme preference
- **Fully Responsive**: Optimized for all screen sizes (mobile, tablet, desktop)
- **Smooth Animations**: Powered by Motion (Framer Motion) for engaging user experience
- **Interactive Components**: 
  - Hero section with call-to-action
  - Services showcase
  - Portfolio/Work gallery
  - Team section
  - Contact form with toast notifications
  - Trusted by section featuring client logos
- **Toast Notifications**: User-friendly feedback using React Hot Toast

## 🛠️ Tech Stack

- **React 19** - UI library
- **Vite** - Build tool and dev server
- **Tailwind CSS 4** - Utility-first CSS framework
- **Motion (Framer Motion)** - Animation library
- **React Hot Toast** - Toast notification system
- **ESLint** - Code linting

## 📦 Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/Agency-Landing-Page.git
cd Agency-Landing-Page
```

2. Install dependencies:
```bash
npm install
```

## 🎯 Usage

### Development

Start the development server:
```bash
npm run dev
```

The application will be available at `http://localhost:5173` (or the next available port).

### Build

Create a production build:
```bash
npm run build
```

The optimized files will be in the `dist` directory.

### Preview Production Build

Preview the production build locally:
```bash
npm run preview
```

### Linting

Run ESLint to check for code issues:
```bash
npm run lint
```

## 📁 Project Structure

```
Agency-Landing-Page/
├── public/                 # Static assets
│   ├── favicon.ico
│   └── vite.svg
├── src/
│   ├── assets/            # Images, icons, and other assets
│   ├── components/        # React components
│   │   ├── ContactUs.jsx
│   │   ├── Footer.jsx
│   │   ├── Hero.jsx
│   │   ├── Navbar.jsx
│   │   ├── OurWork.jsx
│   │   ├── ServiceCard.jsx
│   │   ├── Services.jsx
│   │   ├── Teams.jsx
│   │   ├── ThemeToggleBtn.jsx
│   │   ├── Title.jsx
│   │   └── TrustedBy.jsx
│   ├── App.jsx            # Main application component
│   ├── main.jsx           # Application entry point
│   └── index.css          # Global styles
├── index.html             # HTML template
├── package.json           # Dependencies and scripts
├── vite.config.js         # Vite configuration
└── eslint.config.js       # ESLint configuration
```

## 🎨 Components Overview

- **Navbar**: Navigation bar with theme toggle
- **Hero**: Main hero section with headline and CTA
- **TrustedBy**: Showcase of client logos
- **Services**: Grid of service offerings
- **OurWork**: Portfolio/work gallery
- **Teams**: Team member showcase
- **ContactUs**: Contact form with validation
- **Footer**: Footer with links and social media

## 🌙 Theme System

The application includes a built-in theme system that:
- Toggles between light and dark modes
- Persists theme preference in localStorage
- Applies theme across all components

## 📝 Customization

To customize the landing page:

1. **Content**: Edit component files in `src/components/`
2. **Styling**: Modify Tailwind classes or add custom styles in `src/index.css`
3. **Assets**: Replace images in `src/assets/`
4. **Colors**: Update Tailwind theme configuration for brand colors

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

Created with ❤️ for modern digital agencies.

---

For more information or questions, please open an issue on GitHub.
