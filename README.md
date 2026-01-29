# Likhitha D S - Portfolio Website

A high-end Gen-Z portfolio website with cyberpunk aesthetic, featuring dark theme with neon pink accents, glassmorphism UI, and smooth animations.

## Features

- 🎨 Cyberpunk/Rave aesthetic with neon pink theme
- 🌟 Glassmorphism UI cards with neon borders
- ✨ Custom cursor with glow effects
- 🎭 Smooth animations and page transitions
- 📱 Fully responsive design
- 🔥 Particle effects and 3D floating elements
- 📧 Contact form with MySQL database integration
- ⚡ Built with Next.js 14 and TypeScript

## Tech Stack

- **Framework**: Next.js 14 with App Router
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Animations**: Framer Motion
- **Database**: MySQL
- **Fonts**: Orbitron, Rajdhani

## Setup Instructions

### Prerequisites
- Node.js 18+ installed
- MySQL server running locally

### Installation

1. **Install dependencies**:
   ```bash
   npm install
   ```

2. **Database Setup**:
   - Make sure MySQL is running on your system
   - Update the database configuration in `app/api/contact/route.ts`:
     ```typescript
     const dbConfig = {
       host: 'localhost',
       user: 'root',
       password: 'your_mysql_password', // Add your MySQL password
       database: 'portfolio_db'
     }
     ```
   - The database and table will be created automatically when the first contact form is submitted

3. **Run the development server**:
   ```bash
   npm run dev
   ```

4. **Open your browser** and navigate to `http://localhost:3000`

## Project Structure

```
├── app/
│   ├── api/contact/          # Contact form API route
│   ├── components/           # Reusable components
│   ├── globals.css          # Global styles and animations
│   ├── layout.tsx           # Root layout with navigation
│   └── page.tsx             # Main portfolio page
├── public/                  # Static assets
├── tailwind.config.js       # Tailwind configuration
└── package.json            # Dependencies and scripts
```

## Sections

1. **Home**: Hero section with 3D floating elements and animated text
2. **About**: Professional introduction with glassmorphic card
3. **Skills**: Interactive skill cards with hover effects
4. **Projects**: Showcase of key projects with tech stacks
5. **Experience**: Timeline-style experience display
6. **Education**: Academic background with CGPA
7. **Contact**: Animated contact form with database integration

## Customization

### Colors
The neon pink theme can be customized in `tailwind.config.js`:
```javascript
colors: {
  'neon-pink': '#ff0080',
  'dark-purple': '#1a0033',
}
```

### Animations
Custom animations are defined in `globals.css` and can be modified:
- Cursor glow effects
- Floating elements
- Particle animations
- Card hover effects

## Deployment

### Build for production:
```bash
npm run build
npm start
```

### Deploy to Vercel:
1. Push your code to GitHub
2. Connect your repository to Vercel
3. Configure environment variables for database
4. Deploy automatically

## Database Schema

The contact form creates a `contacts` table with:
- `id` (AUTO_INCREMENT PRIMARY KEY)
- `name` (VARCHAR 255)
- `email` (VARCHAR 255)
- `message` (TEXT)
- `created_at` (TIMESTAMP)

## Performance Features

- Optimized animations with Framer Motion
- Lazy loading for smooth scrolling
- Responsive design for all devices
- SEO-friendly structure
- Fast loading with Next.js optimization

## Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge

## License

This project is created for Likhitha D S's personal portfolio.

---

**Created with 💖 and neon dreams by Likhitha D S**