# Manufacturing ERP System - ODOO x NMIT Hackathon 2025

Complete manufacturing management system with React.js frontend and Node.js backend integrated with MongoDB and real-time updates.

## 🚀 Quick Start

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Sudipborad/odoo_NMIT_FINAL.git
   cd odoo_NMIT_FINAL
   ```

2. **Install MongoDB** (if not installed):
   - Download from https://www.mongodb.com/try/download/community
   - Create data directory: `mkdir C:\data\db`

3. **Run the system**:
   ```bash
   # Double-click start-system.bat or run:
   start-system.bat
   ```

4. **Login**:
   - Email: `manager@manufacturing.com`
   - Password: `password123`

## 📁 Project Structure

```
├── backend/                 # Node.js + Express + MongoDB
│   ├── src/
│   │   ├── api/            # REST API routes
│   │   ├── models/         # MongoDB models
│   │   ├── config/         # Database config
│   │   └── websockets/     # Real-time updates
│   └── seed.js             # Sample data
├── react-frontend/         # React.js + TypeScript + Tailwind
│   └── src/
│       ├── components/     # UI components
│       └── services/       # API integration
└── start-system.bat       # System startup script
```

## ✨ Features

### Dashboard
- Real-time KPI cards (Total Orders, Completed, In Progress, Delayed)
- Manufacturing orders overview with live updates
- Search and filter functionality

### Manufacturing Orders
- **Auto Order Number Generation**: Sequential numbering (MO-YYYY-MM-XXX)
- **Auto BOM Selection**: Automatically selects BOM when product is chosen
- **Date Validation**: Prevents past date selection
- Order status tracking and progress monitoring

### Work Centers
- Machine and location management
- Capacity and utilization tracking
- Real-time status updates

### Live Shop Floor
- Real-time work center monitoring
- **QR Code Generation**: Download QR codes for work centers
- Status control (Start/Stop/Maintenance/Complete)

### QR Scanner
- **Upload & Scan QR Codes**: Upload QR images to scan work centers
- **Status Management**: Update work center status via QR scanning
- **Auto Redirect**: Automatically redirects to Live Shop Floor after updates

### Stock Ledger
- Inventory tracking with MongoDB integration
- Product categories and search
- Stock levels and valuations (₹ currency)

### Bills of Material
- Component and operation definitions
- Cost calculations (₹ currency)
- BOM management interface

### Product Master
- Product catalog management
- Cost tracking in ₹ (Indian Rupees)
- Stock level monitoring

## 🔧 Technology Stack

**Frontend:**
- React 18 + TypeScript
- Tailwind CSS
- Socket.io-client
- Axios

**Backend:**
- Node.js + Express
- MongoDB + Mongoose
- Socket.io
- JWT Authentication
- Nodemailer (Email OTP)

## 🔄 Real-time Features

- Live dashboard updates
- Manufacturing order status changes
- Work center modifications
- Inventory movements
- QR code scanning integration

## 🗄️ Database Models

- **Users**: Authentication and roles
- **Manufacturing Orders**: Production tracking
- **Work Centers**: Machine management
- **Products**: Inventory items
- **Bills of Material**: Product recipes
- **Stock Ledger**: Inventory movements

## 🔐 Authentication

JWT-based authentication with role-based access:
- Manager: Full access
- Operator: Limited access
- Email OTP verification for signup

## 📊 Sample Data

The system includes pre-populated data:
- 2 users (manager, operator)
- 4 products (furniture components)
- 3 work centers
- 2 manufacturing orders

## 🚀 Manual Setup

If you prefer manual setup:

1. **Backend**:
   ```bash
   cd backend
   npm install
   npm run seed    # Populate database
   npm start       # Start server on port 5000
   ```

2. **Frontend**:
   ```bash
   cd react-frontend
   npm install
   npm start       # Start on port 3000
   ```

## 🌐 API Endpoints

- `POST /api/auth/login` - User authentication
- `POST /api/auth/signup` - User registration with OTP
- `GET /api/dashboard/kpis` - Dashboard metrics
- `GET /api/manufacturing-orders` - Production orders
- `GET /api/work-centers` - Work centers
- `GET /api/products` - Inventory items
- `GET /api/bills-of-material` - BOMs
- `POST /api/qr-codes/work-center/:id` - Generate QR codes

## 🔧 Configuration

Environment variables in `backend/.env`:
- `MONGODB_URI`: Database connection
- `JWT_SECRET`: Authentication secret
- `PORT`: Server port (default: 5000)
- `EMAIL_USER`: Gmail for OTP
- `EMAIL_PASS`: Gmail app password

## 🎯 Key Enhancements

- **Currency**: All monetary values in ₹ (Indian Rupees)
- **Auto Order Numbers**: Sequential generation (MO-2024-01-001)
- **Smart BOM Selection**: Auto-selects BOM based on product
- **QR Integration**: Complete QR workflow for shop floor management
- **Date Validation**: Prevents scheduling in the past
- **Real-time Updates**: Live data synchronization across all modules

## 👥 Team

Developed for ODOO x NMIT Hackathon 2025

## 📄 License

This project is licensed under the MIT License.