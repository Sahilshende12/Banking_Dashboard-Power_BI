# 🏦 Banking Dashboard – Power BI Project

## 📌 Problem Statement
The objective of this project is to **develop a basic understanding of risk analytics in banking and financial services** and explore how data can be used to minimize the risk of losing money while lending to customers.  

---

## 💡 Solution
Using **Power BI** and its latest visualization tools, we created interactive dashboards that enable banks to:
- Analyze applicant profiles.
- Predict the likelihood of loan repayment.
- Make data-driven lending decisions.

If an applicant is likely to repay the loan, the system suggests approval; otherwise, rejection.

---

## 📊 About Dataset
The dataset contains detailed banking and client information across multiple interlinked tables:
- **Banking Relationship**
- **Client-Banking**
- **Gender**
- **Investment Advisor**
- **Period**

Relationships between these tables are built using **Primary Keys** and **Foreign Keys**.

---

## 🧹 Data Cleaning
Performed the following transformations in **Client-Banking** table:
- Created **Engagement Timeframe** column – showing the timeline of client’s relationship with the bank.
- Created **Engagement Days** column – total days since client joined the bank (`DATEDIFF` function).
- Created **Income Band** column – binning income into:
  - Low: `< 100,000`
  - Mid: `< 300,000`
- Created **Processing Fees** column – e.g., if Fee Structure is *High*, Processing Fee = `0.05`.

---

## 📌 KPIs
- **Total Clients** – Count of unique clients.
- **Total Loan** – Bank Loan + Business Lending + Credit Cards Balance.
- **Bank Loan** – Loan amount to be repaid by client.
- **Business Lending** – Loan amount given to small businesses.
- **Total Deposit** – Sum of deposits across all account types.
- **Total Fees** – Fees charged for account services.
- **Bank Deposit** – Money deposited in the bank.
- **Checking Account Amount** – Transaction-ready funds.
- **Total CC Amount** – Credit card financing provided by the bank.
- **Saving Account Amount** – Interest-bearing deposit accounts.
- **Foreign Currency Amount** – Accounts held in non-domestic currency.
- **Engagement Account** – Length of client’s relationship with the bank.
- **Credit Cards Balance** – Outstanding credit card debt.

---

## 📊 Visualizations
Developed interactive dashboards in **Power BI**:
1. **Home Dashboard** – High-level KPIs and metrics.
2. **Loan Analysis Dashboard** – Breakdown of loan-related metrics.
3. **Deposit Analysis Dashboard** – Account-wise deposit distribution.
4. **Summary Dashboard** – Consolidated metrics view.

---

## 📈 Conclusion
- Power BI dashboards are powerful tools for **banking operations analytics**.
- Enables quick insights into:
  - Total loan distribution.
  - Bank types with highest client numbers (e.g., private banks lead).
  - Nationalities with highest loan values.
  - Account type-wise fund distribution.
- Helps banks build **strategies to increase clients** and manage lending risk.

---

## 🚀 Future Work
- Expand metrics for **loan repayment prediction**.
- Automate **alerts** for high-risk loan applicants.
- Add **drill-through reports** for individual client profiles.

---

## 📜 How to Use
1. Download the **Power BI `.pbix` file** from this repository.
2. Open in **Power BI Desktop**.
3. Ensure dataset paths are updated to match your environment.
4. Refresh the dataset to view live results.

---

## 🏷️ Author
**Sahil Shende**  
💼 Data Analyst | SQL | Power BI | Tableau | Excel  
📧 sahilshende18@gmail.com 
🌐 [LinkedIn Profile](linkedin.com/in/sahilshendeofficial)


