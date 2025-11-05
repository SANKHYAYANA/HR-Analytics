# HR Analytics - Employee Attrition Analysis

## Project Overview

This project analyzes employee attrition patterns in a company experiencing high turnover rates. The goal is to identify key factors contributing to employee departures and provide actionable insights to improve retention.

## Business Problem

A growing company is facing a high attrition rate among their employees. The objective is to:
- Identify patterns and factors leading to employee attrition
- Analyze which employee segments are most at risk
- Provide data-driven recommendations to reduce turnover
- Help retain valuable employees and reduce recruitment costs

## Dataset

Source: employees.csv

Size: 14,999 employee records (11,991 after cleaning)

Features:
- satisfactoryLevel - Employee satisfaction score (0-1)
- lastEvaluation - Last performance evaluation score (0-1)
- numberOfProjects - Number of projects assigned
- avgMonthlyHours - Average monthly working hours
- timeSpent.company - Years spent at the company
- workAccident - Whether the employee had a workplace accident (0/1)
- left - Target variable: Whether employee left (0/1)
- promotionInLast5years - Whether promoted in last 5 years (0/1)
- dept - Department (sales, technical, support, etc.)
- salary - Salary level (low, medium, high)

## Methodology

### 1. Data Loading
- Imported dataset using Pandas
- Initial exploration with .head(), .tail(), .shape(), .info()

### 2. Data Cleaning
- Identified and removed 3,008 duplicate records
- Verified no missing values
- Final clean dataset: 11,991 records

### 3. Exploratory Data Analysis (EDA)
- Analyzed distribution of employees across departments
- Examined relationship between attrition and:
  - Department
  - Salary level
  - Number of projects
  - Work accidents
  - Promotions
  - Tenure (time spent at company)

### 4. Visualization
- Created countplots with attrition as hue
- Visualized patterns across 6 key variables
- Used Seaborn and Matplotlib for clear, interpretable plots

## Key Findings

### Major Attrition Drivers:

1. Department Impact
   - Sales, Technical, and Support departments show highest attrition numbers
   - These are high-pressure, client-facing roles

2. Salary Level (CRITICAL FACTOR)
   - Employees with low salary have significantly higher attrition rates
   - Strong correlation with turnover

3. Workload (Number of Projects)
   - Too few projects (2): Employees feel underutilized and bored
   - Too many projects (6-7): Employees experience burnout
   - Optimal range (3-5): Best retention rates

4. Work Accidents
   - Minimal correlation with attrition
   - Not a primary driver of employee departure

5. Lack of Promotions (CRITICAL FACTOR)
   - Employees who haven't been promoted in 5 years are more likely to leave
   - Particularly severe for long-tenured employees (4+ years)

6. Tenure Patterns
   - Early attrition (0-2 years): Likely due to onboarding issues, culture mismatch
   - Mid-career attrition (4-6 years): Career stagnation, lack of growth opportunities

## Business Insights

### High-Risk Employee Profiles:

Profile 1: The Burnt-Out Star
- 4-6 years tenure
- 6-7 projects
- No promotion in 5 years
- Low salary
- Risk Level: CRITICAL

Profile 2: The Under-Utilized Newcomer
- 0-2 years tenure
- Only 2 projects
- Low engagement
- Risk Level: HIGH

## Recommendations

### Immediate Actions:

1. Compensation Review
   - Conduct market salary analysis for low-paid employees
   - Prioritize raises for high performers with 4+ years tenure
   - Implement retention bonuses

2. Career Development
   - Create clear promotion pathways
   - Set transparent criteria and timelines
   - Offer skills development programs

3. Workload Management
   - Balance project allocation (target: 3-5 projects per employee)
   - Implement workload monitoring systems
   - Prevent both under-utilization and burnout

4. Enhanced Onboarding
   - Improve first 90-day experience
   - Assign mentors to new hires
   - Regular check-ins at 30-60-90 days

5. Retention Programs
   - Focus on employees with 4+ years and no promotion
   - Quarterly satisfaction surveys
   - Stay interviews (not just exit interviews)

## Technologies Used

- Python 3.8+
- Pandas - Data manipulation and analysis
- Matplotlib - Data visualization
- Seaborn - Statistical data visualization
- Jupyter Notebook - Interactive development environment

## Project Structure

HR-Analytics/
├── HR_Analytics.ipynb
├── employees.csv
├── README.md
└── requirements.txt

## Getting Started

### Prerequisites

Python 3.8 or higher
pip (Python package installer)

### Installation

1. Clone the repository:

git clone https://github.com/SANKHYAYANA/HR-Analytics.git
cd HR-Analytics

2. Install required packages:

pip install -r requirements.txt

3. Open Jupyter Notebook:

jupyter notebook HR_Analytics.ipynb

## Results Summary

- Total Employees Analyzed: 11,991
- Overall Attrition Rate: Approximately 24%
- Primary Drivers: Low salary, lack of promotions, workload extremes
- Most Affected Departments: Sales, Technical, Support

## Future Enhancements

- Add satisfaction level analysis
- Implement correlation matrix and heatmaps
- Build predictive model (Logistic Regression/Random Forest)
- Calculate department-specific attrition rates
- Analyze avgMonthlyHours and lastEvaluation features
- Create interactive dashboard using Plotly/Dash
- Add feature importance ranking

## License

This project is open source and available under the MIT License.

## Author

SANKHYAYANA
- GitHub: @SANKHYAYANA
- LinkedIn: [Your LinkedIn Profile URL]

## Contact

For questions or feedback, please open an issue or reach out via LinkedIn.
