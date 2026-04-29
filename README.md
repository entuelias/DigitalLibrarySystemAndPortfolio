# Digital Library System & Author Portfolio

A modern, high-performance web application built for Mohammed Ali Burhan — a professional author and educator. This project combines a sophisticated personal portfolio with a digital library management system, featuring an interactive UI, multilingual support, and a robust backend integration.

## 🚀 Live Demo
- **Frontend**: [Vercel Deployment](https://digital-library-system-and-portifol.vercel.app/)
- **Backend**: [Render API](https://author-portfolio-backend.onrender.com/) (Example URL)

## ✨ Key Features

- **Dynamic Hero Section**: High-impact, 3D-animated hero slides with smooth transitions using Framer Motion.
- **Multilingual Support**: Fully localized in English and Arabic (RTL support) using `i18next`.
- **Digital Gallery**: Interactive gallery for books, lectures, and events with category filtering and lightboxes.
- **Admin Dashboard**: Secure management interface to add, edit, and delete books in real-time.
- **Premium Aesthetics**: Glassmorphic UI, curated typography (Inter & Playfair Display), and responsive layouts.
- **SEO Optimized**: Dynamic meta tags and SEO best practices for better search engine visibility.
- **Backend Integration**: Express.js server connected to Supabase for persistent data storage and image management.

## 🛠️ Tech Stack

### Frontend
- **Framework**: [React 19](https://react.dev/) + [Vite](https://vitejs.dev/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **Animation**: [Framer Motion](https://www.framer.com/motion/)
- **Icons**: [Lucide React](https://lucide.dev/)
- **State/Routing**: [React Router 7](https://reactrouter.com/)
- **Internationalization**: [i18next](https://www.i18next.com/)

### Backend
- **Runtime**: [Node.js](https://nodejs.org/)
- **Framework**: [Express.js](https://expressjs.com/)
- **Database**: [Supabase](https://supabase.com/) (PostgreSQL + Storage)
- **Security**: [CORS](https://github.com/expressjs/cors), [Express Rate Limit](https://github.com/n67/express-rate-limit)

---

## 📦 Installation & Setup

### Prerequisites
- Node.js (v18+)
- npm or yarn
- A Supabase account

### 1. Clone the repository
```bash
git clone https://github.com/entuelias/DigitalLibrarySystemAndPortfolio.git
cd DigitalLibrarySystemAndPortfolio
```

### 2. Backend Setup
```bash
cd server
npm install
```
Create a `.env` file in the `server` directory:
```env
PORT=5000
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key
ADMIN_PASSWORD=your_secure_password
```
Run the server:
```bash
npm run dev
```

### 3. Frontend Setup
```bash
cd ../client
npm install
```
Create a `.env` file in the `client` directory:
```env
VITE_API_URL=http://localhost:5000
```
Run the client:
```bash
npm run dev
```

---

## 📁 Project Structure

```text
├── client/              # React frontend (Vite)
│   ├── src/
│   │   ├── assets/      # Static images & assets
│   │   ├── components/  # Reusable UI components
│   │   ├── pages/       # Page views (Home, About, Gallery, Admin)
│   │   ├── i18n/        # Translation configurations
│   │   └── services/    # API integration (Axios)
│   └── public/          # Public static files
├── server/              # Node/Express backend
│   ├── index.js         # Entry point & API routes
│   └── .env             # Server environment variables
└── README.md            # Project documentation
```

---

## 🛡️ License
This project is licensed under the ISC License.

## 👨‍💻 Author
**Mohammed Ali Burhan** — Author, Educator, and Visionary.
