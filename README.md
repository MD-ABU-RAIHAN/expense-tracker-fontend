# 💰 Expense Tracker Frontend

A modern, responsive expense tracking application built with React and Vite. This frontend application provides an intuitive interface for managing personal finances, tracking expenses, and monitoring budgets in real-time.

![React](https://img.shields.io/badge/React-18.3.1-blue?logo=react)
![Vite](https://img.shields.io/badge/Vite-7.1.2-646CFF?logo=vite)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-4.1.12-38B2AC?logo=tailwind-css)
![License](https://img.shields.io/badge/License-MIT-green)

## 🌟 Features

### 💳 **Expense Management**

- ➕ **Add Expenses**: Quick expense entry with amount, category, and description
- 📊 **Recent Expenses**: View chronological list of all transactions
- 🏷️ **Category Tracking**: Organize expenses by categories (Food, Transport, Shopping, etc.)
- 💾 **Real-time Updates**: Instant UI updates using React Query

### 📈 **Budget Management**

- 🎯 **Monthly Budget Setting**: Set and edit monthly budget goals
- 📊 **Progress Tracking**: Visual progress bar showing budget utilization
- 💰 **Spending Overview**: Track total spent vs. remaining budget
- ⚡ **Live Budget Updates**: Real-time budget adjustments

### 🔐 **User Authentication**

- 🔑 **Secure Login/Register**: Cookie-based authentication
- 👤 **User Profile Management**: Personal account management
- 🔒 **Protected Routes**: Secure access to dashboard features
- 🚀 **Auto-redirect**: Smart navigation based on auth status

### 🎨 **Modern UI/UX**

- 📱 **Responsive Design**: Mobile-first responsive layout
- 🎨 **Shopify Polaris**: Professional UI components
- 🌈 **TailwindCSS**: Modern utility-first styling
- ⚡ **Fast Loading**: Optimized with Vite bundler

## 🛠️ Tech Stack

### **Frontend Framework**

- **React 18.3.1** - Modern React with hooks and context
- **Vite 7.1.2** - Fast build tool and dev server
- **React Router DOM 7.8.1** - Client-side routing

### **UI & Styling**

- **Shopify Polaris 13.9.5** - Enterprise-grade UI components
- **TailwindCSS 4.1.12** - Utility-first CSS framework
- **Polaris Icons 9.3.1** - Professional icon set

### **State Management & API**

- **TanStack React Query 5.85.3** - Server state management
- **React Context** - Client state management
- **Axios 1.11.0** - HTTP client for API communication

### **Development Tools**

- **ESLint 9.33.0** - Code linting and formatting
- **TypeScript Support** - Type definitions included

## 📁 Project Structure

```
src/
├── components/
│   ├── BudgetSummary/
│   │   └── BudgetSummary.jsx       # Budget overview & progress
│   ├── ExpenseManager/
│   │   └── ExpenseManager.jsx      # Expense CRUD operations
│   ├── contexts/
│   │   ├── ExpenseContext.jsx      # Expense state management
│   │   └── UserContext.jsx         # User authentication state
│   ├── Hero.jsx                    # Dashboard hero section
│   ├── RootLayout.jsx              # Main layout wrapper
│   └── SignInSignUp.jsx            # Authentication forms
├── assets/
│   └── Icons.jsx                   # Custom icon components
├── App.jsx                         # Main application component
├── main.jsx                        # Application entry point
└── index.css                       # Global styles
```

## 🚀 Quick Start

### Prerequisites

- **Node.js** (v18 or higher)
- **npm** or **yarn**
- **Backend API** running on `http://localhost:2100`

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/MD-ABU-RAIHAN/expense-tracker-fontend.git
   cd expense-tracker-fontend
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Start development server**

   ```bash
   npm run dev
   ```

4. **Open in browser**
   ```
   http://localhost:5173
   ```

### Build for Production

```bash
# Build optimized production bundle
npm run build

# Preview production build locally
npm run preview
```

## 🔗 API Integration

The frontend communicates with a Node.js backend API:

### **API Endpoints Used**

- `POST /user` - User registration
- `POST /user/login` - User authentication
- `GET /user` - Get user profile
- `PATCH /user/edit` - Update user budget
- `GET /` - Fetch all expenses
- `POST /expense` - Create new expense

### **Backend Repository**

🔗 [Expense Tracker Backend](https://github.com/MD-ABU-RAIHAN/expense-tracker-backend)

## 📊 Key Components

### **BudgetSummary Component**

- Displays spending overview cards
- Interactive budget editing
- Progress visualization
- Real-time calculations

### **ExpenseManager Component**

- Tabbed interface (Add/Recent/Categories)
- Form validation and error handling
- Category-wise expense grouping
- Empty state management

### **Authentication System**

- Cookie-based session management
- Form validation with error states
- Automatic redirects
- Loading states during API calls

## 🎨 UI Components

Built with **Shopify Polaris** for consistent, professional design:

- **Cards** - Information display containers
- **Forms** - Input fields with validation
- **Buttons** - Action triggers with loading states
- **Tabs** - Navigation between sections
- **Progress Bars** - Visual budget tracking
- **Icons** - Visual enhancement and navigation

## 📱 Responsive Design

- **Mobile-First**: Optimized for mobile devices
- **Tablet Support**: Enhanced layout for medium screens
- **Desktop**: Full-featured desktop experience
- **Grid System**: CSS Grid and Flexbox layouts

## 🔐 Security Features

- **Cookie-based Authentication**: Secure session management
- **Protected Routes**: Unauthorized access prevention
- **Input Validation**: Client-side form validation
- **Error Handling**: Graceful error states and messages

## 🚀 Performance Optimizations

- **Vite Build Tool**: Fast development and optimized builds
- **React Query**: Intelligent caching and background updates
- **Code Splitting**: Optimized bundle loading
- **Lazy Loading**: Component-level optimization

## 📝 Available Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run preview  # Preview production build
npm run lint     # Run ESLint for code quality
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📋 TODO / Roadmap

- [ ] **Dark Mode Support** - Theme switching functionality
- [ ] **Expense Categories** - Custom category creation
- [ ] **Data Export** - PDF/CSV export functionality
- [ ] **Charts & Analytics** - Visual spending analytics
- [ ] **Mobile App** - React Native version
- [ ] **Expense Search** - Advanced filtering and search
- [ ] **Budget Alerts** - Spending limit notifications
- [ ] **Multi-currency** - Support for different currencies

## 🐛 Known Issues

- Budget editing requires page refresh for complete state sync
- Mobile responsive design needs minor adjustments for very small screens

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**MD ABU RAIHAN**

- GitHub: [@MD-ABU-RAIHAN](https://github.com/MD-ABU-RAIHAN)
- Repository: [expense-tracker-fontend](https://github.com/MD-ABU-RAIHAN/expense-tracker-fontend)

## 🙏 Acknowledgments

- **Shopify Polaris** - For the excellent UI component library
- **TailwindCSS** - For the utility-first CSS framework
- **Vite** - For the fast build tool and development experience
- **React Community** - For the amazing ecosystem and tools

---

⭐ **Star this repository if you found it helpful!**

🔗 **Related Projects:**

- [Expense Tracker Backend](https://github.com/MD-ABU-RAIHAN/expense-tracker-backend)
