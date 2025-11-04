## 📖 Overview
This project analyzes customer shopping patterns to uncover insights into revenue drivers, product preferences, and subscription behavior. It replicates a **real-world data analytics workflow** — from data preparation in Python to dashboard visualization in Power BI and presentation in Gamma.

The goal is to demonstrate **end-to-end analytical capability** using industry-standard tools for business decision-making.

---

## 📊 Dataset
- **Records:** 3,900 transactions  
- **Columns:** 18 (including demographics, purchase details, and shopping behavior)  
- **Missing Values:** 37 (review ratings imputed by product category median)  
- **Source:** Internal retail dataset simulating real-world e-commerce data  

Key attributes include:
- Customer demographics (Gender, Age, Subscription Status)
- Purchase details (Product Category, Price, Discount, Rating)
- Shopping preferences (Shipping Type, Promo Codes)

---

## 🧰 Tools & Technologies
| Tool | Purpose |
|------|----------|
| **Python (Pandas, NumPy, Matplotlib)** | Data loading, cleaning, and exploratory analysis |
| **PostgreSQL** | Running SQL queries for business insights |
| **Power BI** | Building interactive dashboards and visualizations |
| **Gamma** | Creating professional reports and presentation slides |

---

## ⚙️ Project Steps

### 1. Data Loading
- Imported dataset using **Pandas**
- Inspected structure with `df.info()` and `df.describe()`

### 2. Data Cleaning
- Handled missing values (37 ratings imputed by category median)
- Removed duplicates and formatted data types
- Engineered new columns: `age_group` and `purchase_frequency_days`

### 3. Exploratory Data Analysis (EDA)
- Analyzed revenue trends by gender, age, and category
- Identified top-rated and high-discount products
- Visualized customer segments using Python plots

### 4. SQL Analysis
- Loaded cleaned data into **PostgreSQL**
- Executed business queries such as:
  - Revenue by gender and subscription status  
  - Top-performing products per category  
  - Repeat buyer patterns

### 5. Dashboard Creation
- Developed **Power BI dashboard** for:
  - Revenue insights  
  - Customer segmentation  
  - Product performance  
  - Age group contribution  
  - Shipping and discount impact

### 6. Reporting & Presentation
- Summarized insights in a **Gamma presentation** with key visuals, metrics, and recommendations.

---

## 📈 Key Insights
- **Male customers** generated 2× more revenue than females.  
- **Non-subscribers** made up **73% of total revenue** despite lower average spend.  
- **Young adults** were the top-spending demographic.  
- **Express shipping users** spent 3.5% more on average.  
- **Loyal customers** (5+ purchases) formed **80%** of the customer base.

---

## 💡 Strategic Recommendations
1. **Boost Subscriptions:** Incentivize non-subscribers to convert.  
2. **Enhance Loyalty Programs:** Reward repeat buyers for long-term retention.  
3. **Optimize Discounts:** Reassess discount policy for high-volume items.  
4. **Target Marketing:** Focus on young adults and high-value discount users.

---

## 🖥️ Dashboard Preview
*(Insert Power BI screenshot or link here)*  
Example:  
[View Power BI Dashboard](#)  

---

## 🚀 How to Run the Project
1. **Clone the repository**
   ```bash
   git clone https://github.com/<yourusername>/customer-shopping-behavior-analysis.git
   ```
2. **Open the Jupyter Notebook**
   ```bash
   jupyter notebook costumer_behavior.ipynb
   ```
3. **Set up PostgreSQL**
   - Create a database and import the cleaned dataset.
   - Run SQL queries provided in the `queries.sql` file.
4. **Open Power BI Dashboard**
   - Load the `.pbix` file to explore visual insights.
5. **View Report**
   - Access the Gamma presentation for summarized findings and recommendations.

---

## 🧾 Project Structure
```
📁 Customer-Shopping-Behavior-Analysis
│
├── costumer_behavior.ipynb       # Python data cleaning & EDA
├── queries.sql                   # SQL business analysis queries
├── dashboard.pbix                # Power BI dashboard file
├── report.pdf                    # Gamma presentation report
├── README.md                     # Project overview
└── data/
    └── customer_shopping_data.csv # Dataset file
```

---

## 🧠 Learning Outcomes
- Complete end-to-end analytics workflow  
- Data cleaning, SQL integration, and dashboard creation  
- Business storytelling through visuals and presentations  

