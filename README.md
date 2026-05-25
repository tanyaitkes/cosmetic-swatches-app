# 💄 Cosmetic Swatches App

A full-stack application to browse and compare cosmetic swatches from all major brands.

## Features

- 🎨 Browse swatches from multiple cosmetic brands
- 🔍 Search and filter by brand, category, and color
- ❤️ Save favorite swatches to your personal collection
- 📊 View detailed color information (hex codes, RGB values, undertones)
- 📱 Responsive design for desktop and mobile
- 🎯 Filter by product category and finish type

## Tech Stack

### Frontend
- **React 18** - UI library
- **Vite** - Build tool
- **Tailwind CSS** - Styling
- **Axios** - HTTP client

### Backend
- **Node.js** - Runtime
- **Express.js** - Web framework
- **PostgreSQL** - Database
- **Sequelize** - ORM

## Getting Started

### Prerequisites
- Node.js 16+
- PostgreSQL 12+

### Installation

1. **Setup Backend**
   ```bash
   cd backend
   npm install
   cp .env.example .env
   npm run db:migrate
   npm run db:seed
   npm start
   ```

2. **Setup Frontend**
   ```bash
   cd ../frontend
   npm install
   npm run dev
   ```

## License

MIT
