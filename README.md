# VanLife 🚐

VanLife is a modern web application for browsing and renting camper vans. It features a public catalog of vans with advanced filtering options and a dedicated host dashboard for owners to manage their fleet, track income, and view customer reviews.

## ✨ Features

- **Van Catalog**: Explore a wide variety of vans (Simple, Rugged, Luxury).
- **Advanced Filtering**: Filter vans by type to find the perfect match for your trip.
- **Detailed Van Profiles**: View high-quality images, descriptions, and pricing for each van.
- **Host Dashboard**:
  - **Income Overview**: Track earnings and view income charts.
  - **Van Management**: List and manage your own fleet of vans.
  - **Reviews**: Read through customer feedback and overall ratings.
- **Responsive Design**: Fully optimized for various screen sizes.
- **Client-side Routing**: Seamless navigation using React Router 6.
- **Mock API**: Fully functional data fetching using MirageJS.

## 🛠️ Technology Stack

- **Frontend**: [React](https://reactjs.org/) (v18)
- **Routing**: [React Router 6](https://reactrouter.com/) (utilizing nested routes and search params)
- **Styling**: Vanilla CSS
- **API Mocking**: [MirageJS](https://miragejs.com/)
- **Build Tool**: [Vite](https://vitejs.dev/)

## 🚀 Getting Started

Follow these steps to get the project up and running locally.

### Prerequisites

- Node.js (Latest LTS recommended)
- npm

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/van-life.git
   ```
2. Navigate to the project directory:
   ```bash
   cd van-life
   ```
3. Install dependencies:
   ```bash
   npm install
   ```

### Running the App

Start the development server:
```bash
npm run dev
```

The application will be available at `http://localhost:5173`.

## 📂 Project Structure

- `pages/`: Individual page components (Home, About, Vans, Host, etc.)
- `components/`: Reusable UI components and Layouts.
- `server.js`: MirageJS configuration and mock data seeds.
- `api.js`: Data fetching logic.

## 📜 License

Distributed under the MIT License.

---
*Created as part of the Scrimba Frontend Career Path.*