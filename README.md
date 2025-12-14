
💔 Customer Churn Dashboard | Power BI
📊 Overview

This project features a comprehensive Power BI dashboard meticulously designed to monitor, analyze, and predict customer churn across a service-based enterprise. It integrates demographic, service usage, and financial data to provide actionable insights crucial for executive decision-making on retention strategies.

The dashboard structure follows data visualization best practices, using a clear, intuitive design to highlight high-risk segments and root causes of attrition.
🛠️ Project Goals & Technical Highlights
Project Goals:

    Diagnose Churn Drivers: Identify the specific factors (e.g., contract type, service quality) contributing to customer departure.

    Assess Risk Profitability: Clearly show the churn rate variance between high-value and low-value customer segments (e.g., those with high Monthly Charges).

    Measure Retention Target: Compare the actual overall retention rate (85%) against a corporate target (90%).

Technical Highlights:

    Data Modeling: Employed a robust Star Schema architecture, linking customer demographics, service usage facts, and date dimensions for efficient slicing.

    Complex DAX Measures: Developed advanced DAX logic to calculate core KPIs, including:

        Churn Rate %: The percentage of customers who have churned, calculated as DIVIDE([Churned Customers], [Total Customers]).

        Lost Monthly Revenue: Aggregated monthly charges of churned customers, quantifying financial loss.

        Average Tenure (Churned): Calculated average time (in months) customers stay before churning (e.g., 22.4 months).

        Retention Rate: Calculated actual retention rate (e.g., 85%) vs. target (90%).

🔍 Key Insights & Analytical Report

The analysis derived from this dashboard is critical for strategic retention planning:

    Financial Drivers: Customers with Month-to-Month Contracts and High Monthly Charges represent the highest risk group, contributing disproportionately to the Lost Monthly Revenue.

    Operational Performance:

        Retention Gap: The actual retention rate (85%) is short of the target (90%), indicating an immediate need for intervention.

        Service Impact: Lack of Tech Support and Fiber Optic Internet (due to common reliability issues) are highly correlated with churn.

        Geographic Focus: [City/Region A] has the highest raw number of churned customers, while [City/Region B] shows the highest rate of churn.

💻 Visualizations

The dashboard includes key visuals for diagnostics and segmentation:

    Churn Rate vs. Contract Type: (Bar Chart) Analyzing the stark difference in churn rates between month-to-month and long-term contracts.

    Churned Customers by Tenure: (Histogram) Showing that most churn occurs either very early (within 6 months) or after a specific loyalty threshold.

    Lost Revenue Breakdown: (Treemap/Waterfall Chart) Quantifying the financial impact of churn across different service segments.

    Retention Gauge: Direct performance measure against the set retention target.

    Demographic Heatmap: Visualizing churn correlation with Senior Citizen status and Gender.
