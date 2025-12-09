# Meduhub Landing Page

A stunning 3D interactive landing page for Meduhub - a medical education platform offering NEET and NExT preparation courses.

## Features

- ✨ **3D Interactive Background** - Built with Three.js, React Three Fiber, and Drei
  - Animated DNA helixes
  - Floating molecular structures
  - Interactive particles
  - Mouse-following light effects
  
- 🎨 **Modern UI/UX**
  - Glassmorphism effects
  - Smooth scroll animations
  - Responsive design (Mobile-first)
  - Gradient text and buttons
  
- 📝 **Registration Form**
  - Form validation
  - State/City dropdowns for India
  - MongoDB backend storage
  - Success/Error handling

## Tech Stack

### Frontend
- **React** (Vite)
- **Three.js** + **React Three Fiber** + **Drei**
- **Framer Motion** - Animations
- **GSAP** - Advanced animations
- **Vanilla CSS** - Styling with CSS Variables

### Backend
- **Express.js** - REST API
- **MongoDB** + **Mongoose** - Database
- **CORS** - Cross-origin support

## Getting Started

### Prerequisites
- Node.js 18+ 
- MongoDB (local or Atlas)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/meduhub-landing-page.git
cd meduhub-landing-page
```

2. **Install frontend dependencies**
```bash
npm install
```

3. **Install backend dependencies**
```bash
cd server
npm install
```

4. **Configure MongoDB**

Edit `server/.env` file:
```env
# For local MongoDB:
MONGODB_URI=mongodb://localhost:27017/meduhub

# For MongoDB Atlas:
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/meduhub

PORT=5000
```

### Running the Application

1. **Start MongoDB** (if using local)
```bash
mongod
```

2. **Start the backend server**
```bash
cd server
npm start
# or for development with auto-reload:
npm run dev
```

3. **Start the frontend** (in a new terminal)
```bash
npm run dev
```

4. **Open your browser**
Navigate to `http://localhost:5173`

## Project Structure

```
meduhub-landing-page/
├── src/
│   ├── components/
│   │   ├── Scene3D.jsx        # 3D background scene
│   │   ├── Navbar.jsx         # Navigation bar
│   │   ├── Hero.jsx           # Hero section
│   │   ├── Features.jsx       # Features section
│   │   ├── Courses.jsx        # Courses section
│   │   ├── Testimonials.jsx   # Testimonials carousel
│   │   ├── Footer.jsx         # Footer with CTA
│   │   └── RegistrationModal.jsx # Registration form popup
│   ├── data/
│   │   └── indiaLocations.js  # States and cities data
│   ├── styles/
│   │   └── index.css          # Global styles
│   ├── App.jsx                # Main app component
│   └── main.jsx               # Entry point
├── server/
│   ├── server.js              # Express server & MongoDB
│   ├── package.json
│   ├── .env                   # Environment variables
│   └── .env.example
├── public/
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/health` | Health check |
| POST | `/api/register` | Submit registration |
| GET | `/api/registrations` | Get all registrations (admin) |
| PATCH | `/api/registrations/:id` | Update registration status |

### Registration Request Body
```json
{
  "name": "John Doe",
  "phone": "9876543210",
  "email": "john@example.com",
  "state": "Maharashtra",
  "city": "Mumbai",
  "inquiryType": "register"
}
```

## Responsive Breakpoints

| Breakpoint | Target |
|------------|--------|
| < 480px | Small phones |
| 480-768px | Large phones |
| 768-1024px | Tablets |
| > 1024px | Desktop |

## Performance Optimizations

- Lazy loading of 3D scene
- Optimized particle count for mobile
- CSS containment for animations
- Proper cleanup of Three.js resources

## License

MIT License - Feel free to use this for your own projects!

## Credits

- Content from [meduhub.org](https://www.meduhub.org)
- Icons: Emoji-based for lightweight performance
- 3D: React Three Fiber ecosystem

---

Made with ❤️ for Medical Aspirants
