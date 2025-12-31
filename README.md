# Finful App

> Financial Mindful - A minimalist budget tracker that enforces spending discipline through category-based budgeting

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

## 📱 About

Finful is a Progressive Web App (PWA) designed for families to track budgets with strict financial discipline. All spending must be allocated through budget categories, preventing impulse purchases and promoting mindful financial habits.

### Key Principle
**You cannot spend money that isn't budgeted.** Free balance must be manually allocated to budget categories before spending.

## ✨ Features

- **🏦 Dual Account System**: Separate General (spending) and Investment (saving) accounts
- **📊 Budget Categories**: Link spending to specific budget categories with monthly limits
- **🔄 Monthly Auto-Reset**: Budgets automatically reset on the first of each month
- **💰 Free Balance Tracking**: See unallocated funds at a glance
- **📈 Real-time Calculations**: Dynamic budget remaining, spending percentages, and more
- **📱 PWA Support**: Install on Android devices like a native app
- **🔒 Spending Enforcement**: Pop-up warnings when budget limits are reached
- **📊 Transaction History**: Filter by account, budget, or month
- **➕ Mid-month Adjustments**: Add or reduce budget limits as needed

## 🛠️ Tech Stack

- **Frontend**: React + Tailwind CSS
- **Database**: Supabase (PostgreSQL)
- **Hosting**: Vercel / Lovable
- **Icons**: Lucide React
- **PWA**: Service Worker + Web Manifest

## 🚀 Getting Started

### Prerequisites

```bash
Node.js 18+ 
npm or yarn
```

### Installation

1. Clone the repository
```bash
git clone https://github.com/yourusername/finful-app.git
cd finful-app
```

2. Install dependencies
```bash
npm install
```

3. Set up environment variables
```bash
cp .env.example .env.local
```

Add your Supabase credentials:
```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

4. Run development server
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## 📖 Usage

### Core Workflow

1. **Add Account** → Create general or investment accounts
2. **Add Income** → Record income to general accounts
3. **Create Budget** → Allocate funds to spending categories
4. **Record Spending** → Track expenses through budget categories
5. **Transfer** → Move money between accounts (doesn't affect budgets)

### Monthly Reset

On the first of each month:
- Budget limits reset to original monthly values
- Spending history is preserved (filter by month to view)
- Budget remaining recalculates to full monthly limit

## 🗂️ Project Structure

```
finful-app/
├── public/
│   ├── manifest.json          # PWA manifest
│   └── icons/                 # App icons
├── src/
│   ├── components/
│   │   ├── AccountCard.jsx
│   │   ├── BudgetCard.jsx
│   │   └── ...
│   ├── screens/
│   │   ├── HomeScreen.jsx
│   │   ├── BudgetScreen.jsx
│   │   └── ...
│   ├── utils/
│   │   ├── calculations.js    # Business logic formulas
│   │   └── dummyData.js       # Mock data structure
│   └── App.jsx
├── docs/
│   └── PRD.md                 # Project Requirements Document
└── README.md
```

## 📐 Key Calculations

```javascript
// Free Balance
Free Balance = Account Balance - Sum(Budget Left)

// Budget Left
Budget Left = Current Limit - Total Spent This Month

// Percentage Used
Percentage = (Total Spent / Current Limit) × 100

// Invest This Month
Invest = Sum(Transfers to Investment Accounts in Current Month)
```

## 🎨 Design System

- **Color Palette**: White background + Neon Lime Green accent (#D4FF00)
- **Typography**: Modern sans-serif (Inter/SF Pro Display)
- **Spacing**: Generous whitespace, breathable layout
- **Buttons**: Rounded (24px), 48-56px height
- **Cards**: 12-16px border radius, subtle shadow

## 📱 PWA Installation

### Android
1. Open app in Chrome
2. Tap menu (⋮) → "Install app" or "Add to Home Screen"
3. Confirm installation
4. App icon appears on home screen

### iOS (Safari)
1. Open app in Safari
2. Tap Share button
3. Scroll and tap "Add to Home Screen"
4. Confirm

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📋 Roadmap

- [x] Core budget tracking features
- [x] Monthly reset mechanism
- [x] PWA support
- [ ] Multi-user/family mode
- [ ] Recurring transactions
- [ ] Budget templates
- [ ] Spending analytics & reports
- [ ] Push notifications
- [ ] Dark mode
- [ ] Export data (CSV/PDF)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- Email: your.email@example.com

## 🙏 Acknowledgments

- Design inspiration: Modern fintech apps (Binance, Rocket Money)
- Icons: [Lucide Icons](https://lucide.dev)
- Database: [Supabase](https://supabase.com)

## 📞 Support

If you encounter any issues or have questions:
- Open an [issue](https://github.com/yourusername/finful-app/issues)
- Email: support@finfulapp.com

---

⭐ Star this repo if you find it helpful!

**Built with ❤️ for financial mindfulness**
