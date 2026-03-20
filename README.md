# 📊 Trader Behavior Insights Analysis

## 🧠 Objective

The goal of this project is to analyze the relationship between **Bitcoin market sentiment (Fear vs Greed)** and **trader performance** using historical trading data from Hyperliquid.

This analysis aims to uncover behavioral patterns and generate insights that can help design smarter trading strategies.

---

## 📁 Datasets Used

### 1. Historical Trader Data

Contains detailed trade-level information:

* Account
* Coin
* Execution Price
* Trade Size (Tokens & USD)
* Side (Buy/Sell)
* Timestamp
* Closed PnL
* Fees, Order IDs, etc.

### 2. Bitcoin Fear & Greed Index

* Date
* Classification (Fear / Greed)

---

## ⚙️ Approach

### 🔹 Data Cleaning

* Standardized column names (lowercase, underscores)
* Converted timestamps to datetime format
* Extracted date for merging datasets
* Handled missing/null values

### 🔹 Data Merging

* Merged trading data with sentiment data on **date**

### 🔹 Feature Engineering

* Created profit indicator (`is_profit`)
* Categorized trade sizes (Small, Medium, Large)
* Encoded sentiment (Fear = 0, Greed = 1)
* Converted trade side into numeric format

### 🔹 Exploratory Data Analysis

* Profitability comparison across sentiment
* Win rate analysis
* Trade size and behavior analysis
* Buy vs Sell distribution
* Trader-level performance insights

---

## 📊 Key Insights

* Traders tend to generate **higher average profits during Greed periods**, likely due to bullish market conditions.
* **Win rates decline during Fear phases**, indicating cautious or panic-driven trading behavior.
* Traders take **larger positions during Greed**, reflecting increased risk appetite.
* Market sentiment plays a **significant role in influencing trading decisions and outcomes**.
* A subset of traders performs better during Fear markets, suggesting **contrarian strategies**.

---

## 🛠️ Tools & Technologies

* Python
* Pandas
* NumPy
* Seaborn
* Matplotlib
* Google Colab

---

## 🚀 How to Run

1. Clone the repository:

   ```
   git clone https://github.com/your-username/your-repo-name.git
   ```

2. Install dependencies:

   ```
   pip install pandas numpy matplotlib seaborn
   ```

3. Open the notebook:

   ```
   trader_behavior_analysis.ipynb
   ```

4. Run all cells to reproduce results

---

## 📌 Project Highlights

* End-to-end data analysis pipeline
* Real-world noisy dataset handling
* Insight-driven approach (not just visualization)
* Focus on behavioral finance patterns

---

## 👤 Author

Shambhavi Gunda
Aspiring Data Scientist

---

## 📬 Submission

This project is submitted as part of the **Junior Data Scientist – Trader Behavior Insights** assignment.
