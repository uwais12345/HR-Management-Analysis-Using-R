# HR Management Analytics Dashboard

An interactive **Shiny Dashboard** for analyzing and visualizing HR analytics data. This project provides comprehensive insights into employee demographics, engagement, performance, and attrition patterns across different departments.

![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![Shiny](https://img.shields.io/badge/Shiny-3d8fc6?style=for-the-badge&logo=r&logoColor=white)
![ggplot2](https://img.shields.io/badge/ggplot2-FF6F00?style=for-the-badge&logo=r&logoColor=white)

## 📊 Project Overview

This interactive dashboard enables HR professionals and business analysts to explore and understand workforce metrics through dynamic visualizations. The application allows department-based filtering and presents data across three main analytical areas:

- **Overview**: Key metrics, demographics, and general workforce statistics
- **Employee Engagement**: Job involvement, work-life balance, and managerial relationships
- **Attrition Analysis**: Detailed breakdown of employee turnover patterns

## ✨ Features

### Dashboard Capabilities

- **Department-Based Filtering**: Dynamically filter all visualizations by department
- **Interactive Value Cards**: Real-time display of total employees, average salary, and average age
- **Multi-Tab Interface**: Organized analysis across three focused tabs

### Visualizations Include

#### Overview Tab
- Gender distribution (pie chart)
- Age distribution (histogram)
- Education field breakdown (bar chart)
- Attrition rates by department (stacked bar chart)
- Job satisfaction levels (bar chart)
- Performance ratings distribution (bar chart)
- Training frequency analysis (bar chart)

#### Employee Engagement Tab
- Job involvement by department (box plot)
- Years with current manager (histogram)
- Work-life balance ratings (bar chart)

#### Attrition Analysis Tab
- Attrition patterns by age group (histogram)
- Attrition by job role (proportional bar chart)
- Attrition by gender (proportional bar chart)

## 🛠️ Technologies Used

- **R** - Statistical computing and data analysis
- **Shiny** - Web application framework for R
- **shinydashboard** - Dashboard components and layout
- **ggplot2** - Data visualization and graphics
- **Base R** - Data manipulation and statistical operations

## 📁 Project Structure

```
R project/
│
├── Department Based Dashboard for overview.R    # Main Shiny application
├── HR_Analytics.csv                              # Employee dataset
├── HR_MANAGEMENT_ANALYSIS[1].pptx               # Presentation documentation
└── README.md                                     # Project documentation
```

## 🚀 Getting Started

### Prerequisites

Ensure you have R installed on your system. You can download it from [CRAN](https://cran.r-project.org/).

### Required R Packages

Install the necessary packages by running:

```r
install.packages(c("shiny", "ggplot2", "shinydashboard"))
```

### Installation & Setup

1. **Clone or download this repository**

2. **Navigate to the project directory**
   ```r
   setwd("path/to/R project")
   ```

3. **Ensure the data file is in the same directory**
   - The `HR_Analytics.csv` file should be in the project root

### Running the Application

You can run the dashboard using either of these methods:

**Method 1: Using RStudio**
- Open `Department Based Dashboard for overview.R` in RStudio
- Click the "Run App" button in the top-right corner

**Method 2: Using R Console**
```r
library(shiny)
runApp("Department Based Dashboard for overview.R")
```

The dashboard will open in your default web browser, typically at `http://127.0.0.1:XXXX`.

## 📈 Data Description

The `HR_Analytics.csv` dataset contains employee information with the following key attributes:

| Column | Description |
|--------|-------------|
| `EmpID` | Unique employee identifier |
| `Age` | Employee age |
| `Gender` | Employee gender |
| `Department` | Department name |
| `JobRole` | Job role/position |
| `MonthlyIncome` | Monthly salary |
| `Attrition` | Whether employee left (Yes/No) |
| `JobSatisfaction` | Satisfaction rating (1-4) |
| `PerformanceRating` | Performance score |
| `EducationField` | Field of education |
| `TrainingTimesLastYear` | Number of trainings attended |
| `YearsWithCurrManager` | Years with current manager |
| `WorkLifeBalance` | Work-life balance rating |
| `JobInvolvement` | Job involvement level |

*And additional demographic and employment-related fields*

## 💡 Usage Guide

1. **Select Department**: Use the dropdown in the sidebar to filter data by department
2. **Navigate Tabs**: Switch between Overview, Employee Engagement, and Attrition Analysis tabs
3. **View Metrics**: Value boxes at the top display key statistics for the selected department
4. **Analyze Visualizations**: Scroll through various charts to gain insights into workforce patterns

## 🎯 Use Cases

This dashboard is ideal for:

- **HR Managers**: Monitor workforce demographics and identify retention challenges
- **Business Analysts**: Analyze employee performance and engagement trends
- **Department Heads**: Understand team composition and training needs
- **Executives**: Make data-driven decisions about workforce planning

## 🤝 Contributing

Contributions are welcome! Feel free to:

- Report bugs or issues
- Suggest new features or visualizations
- Improve code efficiency
- Enhance documentation

## 📄 License

This project is available for educational and professional portfolio purposes.

## 👤 Author

**Mohamed Uwais M N**

- Portfolio: [View Portfolio](http://localhost:5173/)
- LinkedIn: [Mohamed Uwais M N](https://www.linkedin.com/in/mohamed-uwais-m-n/)

## 📝 Notes

- Ensure the CSV file path in the R script matches your local setup
- The dashboard is optimized for desktop viewing
- For large datasets, consider implementing pagination or data aggregation

---

⭐ If you find this project helpful, please consider giving it a star!
