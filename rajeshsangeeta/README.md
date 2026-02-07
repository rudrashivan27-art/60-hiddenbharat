# HiddenBharat - Tourism Platform

> **Discover India's Underrated Destinations**

A modern full-stack web application showcasing India's hidden gems, unique festivals, and AI-powered personalized travel itinerary generation.

![HiddenBharat](https://img.shields.io/badge/Status-Production--Ready-success)
![React](https://img.shields.io/badge/React-18.x-blue)
![Node.js](https://img.shields.io/badge/Node.js-18.x-green)
![MongoDB](https://img.shields.io/badge/MongoDB-Latest-brightgreen)

---

## 🌟 Features

### Core Functionality
- ✅ **Underrated Destinations**: Browse 10+ hidden gems across India with detailed information
- ✅ **Monthly Festivals**: Explore 12 unique festivals covering all months
- ✅ **AI Trip Planner**: Generate personalized itineraries based on budget, days, and travel preferences
- ✅ **User Authentication**: Secure JWT-based signup/login system
- ✅ **Save Itineraries**: Logged-in users can save and manage their travel plans
- ✅ **Review System**: Add reviews and ratings to destinations

### UI/UX Features
- ✨ **Premium Design**: Inspired by incredibleindia.gov.in
- ✨ **Flip Card Animations**: Interactive destination cards
- ✨ **Scroll Animations**: Framer Motion powered smooth transitions
- ✨ **Glassmorphism**: Modern blur effects on navigation
- ✨ **Gradient Text**: Animated gradient branding
- ✨ **Fully Responsive**: Mobile, tablet, and desktop optimized
- ✨ **Comprehensive Spacing**: Consistent padding/margin system throughout

---

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI library
- **React Router DOM** - Client-side routing
- **Framer Motion** - Animations
- **Axios** - HTTP client
- **React Icons** - Icon library
- **CSS3** - Modern styling with variables and animations

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication tokens
- **bcryptjs** - Password hashing
- **CORS** - Cross-origin resource sharing

---

## 📁 Project Structure

```
rajeshsangeeta/
├── client/                    # React Frontend
│   ├── public/
│   ├── src/
│   │   ├── components/       # Reusable components
│   │   │   ├── Navbar/
│   │   │   ├── Footer/
│   │   │   ├── DestinationCard/
│   │   │   ├── FestivalCard/
│   │   │   ├── ItineraryForm/
│   │   │   ├── ItineraryResult/
│   │   │   ├── Auth/
│   │   │   ├── ProtectedRoute/
│   │   │   └── Loading/
│   │   ├── pages/            # Page components
│   │   │   ├── Home/
│   │   │   ├── Destinations/
│   │   │   ├── DestinationDetail/
│   │   │   ├── Festivals/
│   │   │   ├── PlanTrip/
│   │   │   ├── MyPlans/
│   │   │   ├── About/
│   │   │   └── Auth/
│   │   ├── services/         # API services
│   │   ├── App.js
│   │   ├── App.css
│   │   └── index.js
│   ├── package.json
│   └── .env
│
├── server/                    # Node.js Backend
│   ├── models/               # Mongoose schemas
│   │   ├── User.js
│   │   ├── Destination.js
│   │   ├── Festival.js
│   │   └── Itinerary.js
│   ├── routes/               # API routes
│   │   ├── auth.js
│   │   ├── destinations.js
│   │   ├── festivals.js
│   │   └── itineraries.js
│   ├── controllers/          # Business logic
│   │   ├── authController.js
│   │   ├── destinationController.js
│   │   ├── festivalController.js
│   │   └── itineraryController.js
│   ├── middleware/           # Auth, validation
│   │   └── auth.js
│   ├── config/               # DB config
│   │   └── db.js
│   ├── utils/                # Helper functions
│   │   └── itineraryAlgorithm.js
│   ├── seed/                 # Sample data
│   │   └── seedData.js
│   ├── server.js
│   ├── package.json
│   └── .env
│
└── README.md
```

---

## 🚀 Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- npm or yarn

### 1. Clone Repository
```bash
cd c:/Users/VETIAS/Downloads/rajeshsangeeta
```

### 2. Backend Setup
```bash
# Navigate to server directory
cd server

# Install dependencies
npm install

# Create .env file (or use existing one)
# Add the following:
MONGODB_URI=mongodb://localhost:27017/hiddenbharat
JWT_SECRET=your_secret_key_here
PORT=5000
NODE_ENV=development

# Seed the database with sample data
npm run seed

# Start the server
npm run dev
# Server runs on http://localhost:5000
```

### 3. Frontend Setup
```bash
# Navigate to client directory (from root)
cd client

# Install dependencies (already done if using existing installation)
npm install

# Create .env file (or use existing one)
# Add the following:
REACT_APP_API_URL=http://localhost:5000/api

# Start the development server
npm start
# App runs on http://localhost:3000
```

---

## 📊 Database Seeding

The project includes comprehensive seed data:

**10+ Destinations:**
- Ziro Valley (Arunachal Pradesh)
- Mawlynnong (Meghalaya)
- Spiti Valley (Himachal Pradesh)
- Majuli Island (Assam)
- Gokarna (Karnataka)
- Tawang (Arunachal Pradesh)
- Hampi (Karnataka)
- Khajjiar (Himachal Pradesh)
- Dhanushkodi (Tamil Nadu)
- Chopta (Uttarakhand)

**12 Festivals (All Months):**
- January: Pongal
- February: Surajkund Mela, Goa Carnival
- June: Hemis Festival, Ambubachi Mela
- August: Onam
- September: Ziro Music Festival
- October: Durga Puja, Navratri
- November: Pushkar Camel Fair
- December: Hornbill Festival, Rann Utsav

To seed the database:
```bash
cd server
npm run seed
```

---

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/signup` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/profile` - Get user profile (Protected)

### Destinations
- `GET /api/destinations` - Get all destinations (with filters)
- `GET /api/destinations/:id` - Get single destination
- `POST /api/destinations/:id/reviews` - Add review (Protected)

### Festivals
- `GET /api/festivals` - Get all festivals
- `GET /api/festivals/month/:month` - Get festivals by month
- `GET /api/festivals/:id` - Get single festival

### Itineraries
- `POST /api/itineraries/generate` - Generate itinerary (Public)
- `POST /api/itineraries` - Save itinerary (Protected)
- `GET /api/itineraries` - Get user's itineraries (Protected)
- `DELETE /api/itineraries/:id` - Delete itinerary (Protected)

---

## 🎨 Design System

### Spacing System
```css
--spacing-xs: 0.5rem   (8px)
--spacing-sm: 1rem     (16px)
--spacing-md: 1.5rem   (24px)
--spacing-lg: 2rem     (32px)
--spacing-xl: 3rem     (48px)
--spacing-2xl: 4rem    (64px)
--spacing-3xl: 6rem    (96px)
```

### Color Palette
- Primary: `#ff6b35` (Orange)
- Secondary: `#004e89` (Blue)
- Accent: `#f77f00` (Gold)

### Typography
- Font Family: **Poppins** (Google Fonts)
- Headings: 700-800 weight
- Body: 400-500 weight

---

## 🧪 Testing

### Backend Testing
Test API endpoints using tools like:
- Postman
- Thunder Client (VS Code extension)
- cURL

### Frontend Testing
1. Start both servers (backend & frontend)
2. Test user flows:
   - Sign up / Login
   - Browse destinations
   - View destination details
   - Filter festivals by month
   - Generate itinerary
   - Save itinerary (logged in)
   - View saved plans
   - Delete plan

---

## 🎯 Key Features Implementation

### 1. AI Itinerary Algorithm
Located in `server/utils/itineraryAlgorithm.js`

**Algorithm Logic:**
- Filters destinations by budget per day
- Matches travel type (Cultural/Nature/Adventure/Festival)
- Considers month for festival-based trips
- Generates day-wise breakdown
- Calculates budget allocation (35% accommodation, 25% food, 20% transport, 15% activities, 5% misc)
- Provides travel tips based on destination and type

### 2. Flip Card Animation
Destination cards flip on hover to reveal description and CTA button using CSS 3D transforms.

### 3. JWT Authentication
- Passwords hashed using bcrypt (10 salt rounds)
- JWT tokens valid for 30 days
- Token stored in localStorage
- Interceptor adds token to all API requests

### 4. Responsive Design
- Mobile-first approach
- Breakpoints: 480px, 768px, 1024px
- Hamburger menu on mobile
- Flexible grid system

---

## 📝 Environment Variables

### Server (.env)
```
MONGODB_URI=mongodb://localhost:27017/hiddenbharat
JWT_SECRET=your_secret_key
PORT=5000
NODE_ENV=development
```

### Client (.env)
```
REACT_APP_API_URL=http://localhost:5000/api
```

---

## 🚧 Future Enhancements

- [ ] Admin panel for managing destinations/festivals
- [ ] Social sharing of itineraries
- [ ] Integration with Google Maps API
- [ ] Weather information for destinations
- [ ] User profile with avatar upload
- [ ] Booking integration with hotels/flights
- [ ] Multi-language support
- [ ] Progressive Web App (PWA)
- [ ] Email notifications for saved plans
- [ ] Community forum for travelers

---

## 👥 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 🙏 Acknowledgments

- Design inspiration: [Incredible India](https://www.incredibleindia.gov.in/)
- Images: Unsplash
- Icons: React Icons
- Fonts: Google Fonts (Poppins)

---

## 📧 Contact

For questions or support, please open an issue on GitHub.

---

**Built with ❤️ for discovering India's hidden treasures**
