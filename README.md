# Greyloom - Text Reveal Animation Showcase

A sophisticated Next.js application demonstrating advanced text reveal animations using GSAP (GreenSock Animation Platform). This project showcases a fictional design agency website with smooth scrolling and elegant text animations.

## 🎯 Project Overview

**Greyloom** is a single-page website that demonstrates:
- Advanced text reveal animations using GSAP SplitText
- Smooth scrolling with Lenis
- Responsive design with mobile optimization
- Modern React 19 and Next.js 15 patterns
- Elegant typography and minimalist design

## ✨ Features

### Animation Features
- **Text Reveal Animations**: Lines of text animate from bottom to top with staggered timing
- **Scroll-Triggered Animations**: Animations trigger when elements enter the viewport
- **Configurable Delays**: Customizable animation delays for different sections
- **Smooth Easing**: Professional easing curves for natural motion

### Design Features
- **Responsive Layout**: Mobile-optimized with breakpoints at 900px
- **Typography**: Custom fonts (Lay Grotesk, Apercu Mono Pro)
- **Minimalist Design**: Clean black/white aesthetic with gray accents
- **Full-Screen Sections**: Immersive layout with proper spacing

### Technical Features
- **Modern React**: Built with React 19 and Next.js 15
- **Performance Optimized**: Efficient animation handling with GSAP
- **Smooth Scrolling**: Buttery smooth scrolling with Lenis
- **TypeScript Ready**: Easy to convert to TypeScript if needed

## 🛠️ Tech Stack

- **Framework**: Next.js 15.3.1
- **React**: 19.0.0
- **Animation**: GSAP 3.13.0 + SplitText + ScrollTrigger
- **Smooth Scrolling**: Lenis 1.3.1
- **Styling**: Custom CSS with responsive design
- **Fonts**: Lay Grotesk, Apercu Mono Pro

## 📦 Installation

### Prerequisites
- Node.js 18.17 or later
- npm, yarn, pnpm, or bun package manager

### Local Development Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd component-31
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   # or
   bun install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   # or
   bun dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000) to see the application.

## 🚀 Deployment

### Vercel (Recommended)

The easiest way to deploy this Next.js app is using [Vercel](https://vercel.com):

1. **Push your code to GitHub**
2. **Import your repository to Vercel**
3. **Deploy automatically**

Vercel will automatically detect Next.js and optimize the build.

### Manual Server Deployment

#### 1. Build the Application
```bash
npm run build
```

#### 2. Start the Production Server
```bash
npm start
```

#### 3. Environment Variables (if needed)
Create a `.env.local` file for any environment variables:
```env
NEXT_PUBLIC_SITE_URL=https://yourdomain.com
```

### Docker Deployment

Create a `Dockerfile`:
```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

EXPOSE 3000

CMD ["npm", "start"]
```

Build and run:
```bash
docker build -t greyloom-app .
docker run -p 3000:3000 greyloom-app
```

### Nginx Configuration

For production servers, use this Nginx configuration:
```nginx
server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

## 📁 Project Structure

```
component-31/
├── public/                 # Static assets
│   ├── about.jpg          # About section image
│   ├── hero.jpg           # Hero section image
│   └── *.svg              # SVG icons
├── src/
│   ├── app/               # Next.js App Router
│   │   ├── globals.css    # Global styles
│   │   ├── layout.js      # Root layout
│   │   └── page.js        # Main page component
│   └── components/
│       └── Copy.jsx       # Text animation component
├── package.json           # Dependencies and scripts
└── README.md             # This file
```

## 🎨 Customization

### Modifying Animations

The `Copy` component in `src/components/Copy.jsx` controls all text animations:

```jsx
// Animation properties
const animationProps = {
  y: "0%",                    // Final position
  duration: 1,                // Animation duration
  stagger: 0.1,              // Delay between lines
  ease: "power4.out",        // Easing function
  delay: delay,              // Initial delay
};
```

### Changing Colors and Typography

Edit `src/app/globals.css`:
```css
/* Primary colors */
:root {
  --primary-color: #000;
  --secondary-color: #909090;
  --background-color: #fff;
  --accent-color: #202020;
}

/* Typography */
h1 {
  font-size: 3.5rem;
  font-weight: 500;
  letter-spacing: -0.05rem;
}
```

### Adding New Sections

1. Add HTML structure to `src/app/page.js`
2. Wrap text with the `Copy` component
3. Add corresponding CSS in `globals.css`

## 🔧 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## 📱 Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [GSAP](https://greensock.com/gsap/) for powerful animation capabilities
- [Lenis](https://studio-freight.com/lenis/) for smooth scrolling
- [Next.js](https://nextjs.org/) for the amazing React framework
- [Vercel](https://vercel.com/) for seamless deployment

## 📞 Support

If you encounter any issues or have questions:

1. Check the [Issues](../../issues) page
2. Create a new issue with detailed information
3. Include your Node.js version and package manager

---

**Built with ❤️ using Next.js and GSAP**
