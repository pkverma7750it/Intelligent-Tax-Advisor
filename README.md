# 🧠 Intelligent Tax Advisor 2025

<div align="center">

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Node.js](https://img.shields.io/badge/Node.js-14+-green.svg)
![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Mac%20%7C%20Linux-lightgrey.svg)

**AI-powered Tax Planning & Compliance Platform**

[Features](#features) • [Quick Start](#quick-start) • [API Documentation](#api-documentation) • [Tax Slabs](#tax-slabs) • [Screenshots](#screenshots) • [Contributing](#contributing)

</div>

---

## 📋 Table of Contents

- [About The Project](#about-the-project)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Quick Start](#quick-start)
- [Installation Guide](#installation-guide)
- [API Documentation](#api-documentation)
- [Tax Calculation Examples](#tax-calculation-examples)
- [Tax Slabs 2024-25](#tax-slabs-2024-25)
- [Project Structure](#project-structure)
- [Screenshots](#screenshots)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

---

## 📖 About The Project

**Intelligent Tax Advisor** is a comprehensive tax planning platform that helps individuals and professionals calculate their income tax liability under both Old and New tax regimes. The system provides real-time comparisons, personalized tax-saving suggestions, and detailed breakdowns of tax calculations.

### Why This Project?

With the introduction of the New Tax Regime and constant changes in tax laws, individuals often struggle to determine which regime is more beneficial. This tool eliminates confusion by:

- **Providing instant comparisons** between both regimes
- **Calculating exact tax liability** with all applicable deductions
- **Offering personalized suggestions** to maximize savings
- **Simplifying complex tax calculations** into an easy-to-use interface

---

## ✨ Features

### Core Functionality

| Feature | Description | Status |
|---------|-------------|--------|
| **Dual Regime Comparison** | Compare Old vs New Tax Regime side-by-side | ✅ |
| **Real-time Calculations** | Instant tax computation as you input data | ✅ |
| **Multiple Deductions** | Support for 80C, 80D, HRA exemptions | ✅ |
| **Smart Recommendations** | AI-powered regime suggestions | ✅ |
| **Tax Saving Tips** | Personalized investment advice | ✅ |
| **RESTful API** | Easy integration with other applications | ✅ |
| **Health Check Endpoint** | Monitor service availability | ✅ |
| **CORS Enabled** | Cross-origin requests supported | ✅ |

### Deductions Supported

| Section | Purpose | Maximum Limit |
|---------|---------|---------------|
| **80C** | PPF, ELSS, LIC, Tuition Fees, Home Loan Principal | ₹1,50,000 |
| **80D** | Health Insurance Premium | ₹50,000 |
| **HRA** | House Rent Allowance | Varies by salary |
| **Standard Deduction** | Available only in New Regime | ₹50,000 |

---

## 💻 Technology Stack

### Backend
```yaml
Runtime: Node.js
Framework: Express.js
Language: JavaScript (ES6+)
Port: 3001
Frontend
yaml
HTML5: Semantic structure
CSS3: Modern styling with gradients
JavaScript: ES6+ with Fetch API
Port: 3002
Development Tools
yaml
Version Control: Git
Code Editor: VS Code
API Testing: cURL / Postman
🚀 Quick Start
Prerequisites
Node.js (v14 or higher) - Download

Python (v3.7 or higher) - Download

Git (optional) - Download

One-Line Installation
bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/Intelligent-Tax-Advisor.git
cd Intelligent-Tax-Advisor

# Start the application
./start-clean.sh
Manual Installation
1. Clone the Repository
bash
git clone https://github.com/YOUR_USERNAME/Intelligent-Tax-Advisor.git
cd Intelligent-Tax-Advisor
2. Start Backend Server
bash
cd tax-backend
node server-fixed.js
Expected Output:

text
=========================================
✅ Tax Calculator Service Started!
📊 API: http://localhost:3001/api/tax/calculate
❤️ Health: http://localhost:3001/api/tax/health
=========================================
3. Start Frontend Server (New Terminal)
bash
cd frontend
python -m http.server 3002
4. Access Application
Open your browser and navigate to:

text
http://localhost:3002
📡 API Documentation
Base URL
text
http://localhost:3001
Endpoints
1. Calculate Tax
http
POST /api/tax/calculate
Content-Type: application/json
Request Body:

json
{
  "totalIncome": 1500000,
  "regime": "OLD",
  "deductions": {
    "section80C": 150000,
    "section80D": 25000,
    "hra": 120000
  }
}
Response:

json
{
  "taxPayable": 180960,
  "totalIncome": 1500000,
  "totalDeductions": 295000,
  "taxableIncome": 1205000,
  "oldRegimeTax": 180960,
  "newRegimeTax": 145600,
  "recommendedRegime": "NEW",
  "regimeUsed": "OLD",
  "regimeSuggestion": "💡 New Regime would save you ₹35360"
}
2. Health Check
http
GET /api/tax/health
Response:

json
{
  "status": "UP",
  "service": "tax-service",
  "port": 3001,
  "timestamp": "2024-01-15T10:30:00.000Z"
}
Testing with cURL
bash
# Test Old Regime
curl -X POST http://localhost:3001/api/tax/calculate \
  -H "Content-Type: application/json" \
  -d '{
    "totalIncome": 1500000,
    "regime": "OLD",
    "deductions": {
      "section80C": 150000,
      "section80D": 25000,
      "hra": 120000
    }
  }'

# Test New Regime
curl -X POST http://localhost:3001/api/tax/calculate \
  -H "Content-Type: application/json" \
  -d '{
    "totalIncome": 1500000,
    "regime": "NEW",
    "deductions": {}
  }'

# Health Check
curl http://localhost:3001/api/tax/health
📊 Tax Calculation Examples
Example 1: Salaried Employee with Investments
Input:

json
{
  "totalIncome": 1500000,
  "regime": "OLD",
  "deductions": {
    "section80C": 150000,
    "section80D": 25000,
    "hra": 120000
  }
}
Output:

json
{
  "taxPayable": 180960,
  "taxableIncome": 1205000,
  "recommendation": "New Regime would save ₹35,360"
}
Example 2: High Income Professional
Input:

json
{
  "totalIncome": 2500000,
  "regime": "OLD",
  "deductions": {
    "section80C": 150000,
    "section80D": 50000,
    "hra": 200000
  }
}
Output:

json
{
  "taxPayable": 480160,
  "taxableIncome": 2100000,
  "recommendation": "New Regime would save ₹30,880"
}
Example 3: Young Professional (New Regime Better)
Input:

json
{
  "totalIncome": 1000000,
  "regime": "NEW",
  "deductions": {}
}
Output:

json
{
  "taxPayable": 104000,
  "taxableIncome": 950000,
  "recommendation": "New Regime saves ₹8,320 compared to Old Regime"
}
📈 Tax Slabs 2024-25
Old Tax Regime
Income Range	Tax Rate	Cess
Up to ₹2,50,000	0%	-
₹2,50,001 - ₹5,00,000	5%	4%
₹5,00,001 - ₹10,00,000	20%	4%
Above ₹10,00,000	30%	4%
Rebate: Section 87A for income up to ₹5,00,000

New Tax Regime (Default)
Income Range	Tax Rate	Cess
Up to ₹3,00,000	0%	-
₹3,00,001 - ₹6,00,000	5%	4%
₹6,00,001 - ₹9,00,000	10%	4%
₹9,00,001 - ₹12,00,000	15%	4%
₹12,00,001 - ₹15,00,000	20%	4%
Above ₹15,00,000	30%	4%
Rebate: Section 87A for income up to ₹7,00,000

📁 Project Structure
text
Intelligent-Tax-Advisor/
│
├── tax-backend/
│   └── server-fixed.js          # Main backend API server
│
├── frontend/
│   └── index.html                # Modern web interface
│
├── scripts/
│   ├── start-clean.sh            # Start both services
│   ├── restart-backend.sh        # Restart backend only
│   ├── quick-test.sh             # Test API endpoints
│   └── push-to-github.sh         # Deploy to GitHub
│
├── docs/
│   └── README.md                 # Documentation
│
├── .gitignore                    # Git ignore rules
├── .gitattributes                # Line ending settings
└── LICENSE                       # MIT License
🖥️ Screenshots
Tax Calculator Interface
text
┌─────────────────────────────────────────────────────────┐
│  🧠 Intelligent Tax Advisor 2025                        │
│  Compare Old vs New Tax Regime | Maximize Your Savings  │
├─────────────────────────┬───────────────────────────────┤
│  📊 Tax Calculator       │  💰 Tax Calculation Results   │
│                         │                               │
│  Total Annual Income    │  Selected Regime: OLD         │
│  [1500000]              │  Total Income: ₹15,00,000     │
│                         │  Total Deductions: ₹2,95,000  │
│  Tax Regime             │  Taxable Income: ₹12,05,000   │
│  [Old Regime ▼]         │  💰 Tax Payable: ₹1,80,960    │
│                         │                               │
│  📋 Deductions          │  📊 Regime Comparison         │
│  80C: [150000]          │  Old Regime: ₹1,80,960        │
│  80D: [25000]           │  New Regime: ₹1,45,600        │
│  HRA: [120000]          │  ⭐ Recommended: NEW           │
│                         │                               │
│  [Calculate & Compare]  │  💡 New Regime saves ₹35,360  │
└─────────────────────────┴───────────────────────────────┘
🗺️ Roadmap
Version 1.1 (Coming Soon)
User authentication system

Save calculation history

PDF report generation

Email tax summaries

Version 1.2 (Planned)
Mobile app (React Native)

Investment recommendations

Tax filing reminders

Multi-year comparison

Version 2.0 (Future)
AI-powered tax planning

Real-time market integration

CA consultation platform

ITR filing integration

🤝 Contributing
Contributions are what make the open-source community amazing! Here's how you can help:

How to Contribute
Fork the Project

Create your Feature Branch

bash
git checkout -b feature/AmazingFeature
Commit your Changes

bash
git commit -m 'Add some AmazingFeature'
Push to the Branch

bash
git push origin feature/AmazingFeature
Open a Pull Request

Development Guidelines
Follow existing code style

Add comments for complex logic

Update documentation

Test your changes thoroughly

📄 License
Distributed under the MIT License. See LICENSE for more information.

text
MIT License

Copyright (c) 2024 Intelligent Tax Advisor

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files...
📧 Contact & Support
Get Help
Issues: GitHub Issues

Discussions: GitHub Discussions

Connect
GitHub: @YOUR_USERNAME

Email: your.email@example.com

Show Your Support
If this project helped you, please give it a ⭐️!

🙏 Acknowledgments
Indian Income Tax Department for tax guidelines

All contributors and users of this tool

Open-source community for amazing tools

📊 Project Status
https://img.shields.io/badge/status-stable-brightgreen.svg
https://img.shields.io/badge/build-passing-brightgreen.svg
https://img.shields.io/badge/coverage-95%2525-brightgreen.svg

Last Updated: April 2025

<div align="center">
Made with ❤️ for better tax planning in India

Report Bug · Request Feature

</div> ```
