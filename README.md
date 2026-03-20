📌 Project Overview
Medicon is a pharmaceutical manufacturer producing COVID-19 vaccines. This project focuses on evaluating the quality and performance of vaccine doses through statistical analysis. By analyzing experimental data, this project answers critical safety and operational questions, such as:

What is the probability of a dose failing quality standards?

What is the expected duration of the vaccine's effect?

How can we mathematically model the reliability of the production line?

📊 Key Features
Quality Control Analysis: Calculating failure rates and success probabilities for vaccine batches.

Efficacy Modeling: Analyzing the "time of effect" to understand how long doses remain active.

Statistical Insights: Utilizing probability distributions to predict batch performance and inform decision-making.

🛠️ Tech Stack
Language: Python 3.x

Data Analysis: Pandas, NumPy

Statistical Modeling: Scipy.stats

Environment: Jupyter Notebook / PyCharm

📂 Project Structure
Notebook - Medicon Dose Testing.ipynb: Full exploratory data analysis (EDA) and statistical testing.

main.py: Modular Python script for automated testing calculations.

doses.csv: The primary dataset containing dose efficacy and quality metrics.

🚀 Getting Started
Prerequisites
Ensure you have Python installed, then install the necessary dependencies:

Bash
pip install pandas numpy scipy matplotlib
Installation
Clone the repository:

Bash
git clone https://github.com/mauparrava/Medicon-dose-testing.git
Navigate to the project folder:

Bash
cd Medicon-dose-testing
Run the analysis:

Open the .ipynb file in Jupyter to see the step-by-step visual analysis.

Or run python main.py for the scripted output.

📈 Results & Findings

Through statistical modeling of the vaccine trial data, the following insights were derived:

1. Quality & Failure Analysis (Binomial Distribution)
Failure Probability: The probability of a single dose not performing satisfactorily is 9%.

Batch Reliability: In a sample of 10 volunteers, there is only a 1.73% probability that 3 or fewer doses will fail, indicating high batch consistency.

2. Time of Effect Analysis (Normal Distribution & Inferential Stats)
Efficacy Window: There is a 34.12% probability that a dose's effect will manifest in less than 11.5 hours.

Performance Benchmark: The 90th percentile for the time of effect is 19.52 hours, meaning 90% of doses take this long or less to show results.

Statistical Confidence: We are 95% confident that the true population mean for the vaccine's effective time lies between 12.09 and 14.79 hours.
