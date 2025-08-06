# 🎢 Customer Analysis - Theme Park Data Analytics Suite

<div align="center">

![Customer Analytics](https://img.shields.io/badge/Customer-Analytics-FF6B6B?style=for-the-badge&logo=analytics&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Data Science](https://img.shields.io/badge/Data-Science-FF9F00?style=for-the-badge&logo=jupyter&logoColor=white)

[![GitHub Stars](https://img.shields.io/github/stars/MuhammadQasim111/CustomerBehaviourAnalytiics?style=social)](https://github.com/MuhammadQasim111/CustomerBehaviourAnalytiics)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muhammad-qasim-a99057265)
[![GitHub Profile](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/MuhammadQasim111)

*Comprehensive analytics suite for theme park customer behavior and spending pattern analysis*

</div>

---

## 🌟 Overview

This project delivers sophisticated analytics for theme park customer spending patterns, providing actionable insights for business optimization. Through advanced data segmentation and behavioral analysis, it enables data-driven decision making for customer experience enhancement and revenue optimization.

## 🎯 Key Features

### 📊 **Customer Segmentation Analytics**
- **Smart Spending Classification**: Automated categorization of guests into Low, Medium, and High spending segments
- **Threshold-Based Analysis**: Configurable spending thresholds for dynamic segmentation
- **Revenue Pattern Recognition**: Deep insights into customer value distribution

### 🎡 **Park Experience Analysis** 
- **Experience Type Profiling**: Comprehensive analysis across Attractions, Dining, Retail, Entertainment, and Character Meets
- **Average Spend Calculation**: Per-guest, per-visit spending averages by experience category
- **Seasonal Performance Tracking**: Month-over-month experience type performance

### 🔄 **Repeat Visitor Intelligence**
- **Behavioral Shift Detection**: Identification of spending pattern changes in repeat visitors
- **Loyalty Impact Analysis**: Understanding how repeat visits affect spending behavior
- **Customer Lifetime Value**: Progressive spending trend analysis

## 🛠️ Technical Architecture

### **Core Technologies**
```python
🐍 Python 3.8+
📊 Pandas - Advanced data manipulation and analysis
📅 DateTime - Temporal data processing
💾 StringIO - In-memory data handling
```

### **Data Model**
```
📋 fct_guest_spending
├── guest_id: Unique customer identifier
├── visit_date: Transaction timestamp
├── amount_spent: Monetary value (USD)
└── park_experience_type: Experience category
```

## 🚀 Quick Start

### Prerequisites
```bash
# Python 3.8 or higher
python --version

# Required packages
pip install pandas
```

### Installation & Execution

1. **Clone the Repository**
   ```bash
   git clone https://github.com/MuhammadQasim111/CustomerBehaviourAnalytiics.git
   cd CustomerBehaviourAnalytiics
   ```

2. **Run Analysis Modules**
   ```bash
   # Customer spending segmentation
   python guest_spending_segmentation.py
   
   # Park experience analysis
   python park_experience_spending_analysis.py
   
   # Repeat visitor behavior analysis
   python repeat_visitor_spending_shifts.py
   ```

## 📈 Analysis Modules

<details>
<summary><b>🏷️ Guest Spending Segmentation</b></summary>

**File**: `guest_spending_segmentation.py`

**Purpose**: Categorizes customers based on total spending in September 2024

**Key Metrics**:
- Low Spenders: $0 - $49
- Medium Spenders: $50 - $99  
- High Spenders: $100+

**Output**: Guest ID, Total Spending, Spending Segment
</details>

<details>
<summary><b>🎪 Park Experience Spending Analysis</b></summary>

**File**: `park_experience_spending_analysis.py`

**Purpose**: Analyzes average spending patterns across different park experiences in July 2024

**Experience Categories**:
- 🎢 Attractions
- 🍽️ Dining
- 🛍️ Retail
- 🎭 Entertainment
- 👑 Character Meets

**Output**: Experience Type, Average Spending per Visit
</details>

<details>
<summary><b>🔄 Repeat Visitor Spending Shifts</b></summary>

**File**: `repeat_visitor_spending_shifts.py`

**Purpose**: Tracks spending behavior changes in repeat customers

**Analysis Scope**: Multi-visit customer behavior patterns and spending evolution

**Output**: Repeat visitor spending trends and behavioral insights
</details>

## 📊 Sample Data Structure

```csv
guest_id,visit_date,amount_spent,park_experience_type
1,2024-07-05,50.00,Attraction
2,2024-07-06,30.00,Dining
3,2024-07-10,20.50,Retail
4,2024-07-12,40.00,Entertainment
```

## 🎨 Business Intelligence Dashboard

### Key Performance Indicators

| Metric | Description | Business Impact |
|--------|-------------|----------------|
| **Customer LTV** | Lifetime value by segment | Revenue optimization |
| **Experience ROI** | Return on experience investment | Resource allocation |
| **Retention Rate** | Repeat visitor percentage | Customer loyalty |
| **Spend Velocity** | Spending acceleration trends | Growth forecasting |

## 🏆 Business Value

### 💰 **Revenue Optimization**
- Identify high-value customer segments
- Optimize pricing strategies by experience type
- Maximize per-guest spending opportunities

### 🎯 **Customer Experience Enhancement**
- Tailor experiences to spending preferences
- Improve customer satisfaction and retention
- Data-driven experience design

### 📈 **Strategic Planning**
- Seasonal demand forecasting
- Resource allocation optimization
- Marketing campaign targeting

## 🔮 Future Enhancements

- [ ] **Real-time Analytics Dashboard** - Live customer spending monitoring
- [ ] **Predictive Modeling** - Machine learning for spending prediction
- [ ] **Geographic Analysis** - Location-based spending patterns
- [ ] **Cohort Analysis** - Customer lifecycle analytics
- [ ] **A/B Testing Framework** - Experience optimization testing

## 🤝 Contributing

We welcome contributions! Please feel free to submit Pull Requests.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 About the Developer

<div align="center">

### Muhammad Qasim
**Data Analytics Specialist | Business Intelligence Developer**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Muhammad%20Qasim-0077B5?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/muhammad-qasim-a99057265)
[![GitHub](https://img.shields.io/badge/GitHub-MuhammadQasim111-181717?style=flat-square&logo=github)](https://github.com/MuhammadQasim111)

*Passionate about transforming raw data into actionable business insights*

</div>

---

<div align="center">

**⭐ Star this repository if you found it helpful!**

![Visitor Count](https://visitor-badge.glitch.me/badge?page_id=MuhammadQasim111.CustomerBehaviourAnalytiics)
![Last Commit](https://img.shields.io/github/last-commit/MuhammadQasim111/CustomerBehaviourAnalytiics?style=flat-square)

</div>

---

### 📞 Contact & Support

- 💼 **Professional Inquiries**: [LinkedIn](https://www.linkedin.com/in/muhammad-qasim-a99057265)
- 🐛 **Bug Reports**: [GitHub Issues](https://github.com/MuhammadQasim111/CustomerBehaviourAnalytiics/issues)
- 💡 **Feature Requests**: [GitHub Discussions](https://github.com/MuhammadQasim111/CustomerBehaviourAnalytiics/discussions)

*Built with ❤️ for data-driven business growth*
