🍽️ # Zomato-Data-Analysis

This project performs data cleaning, analysis, and visualization on a Zomato dataset to uncover insights about restaurants, customer preferences, and rating trends.
It uses Python, Pandas, NumPy, Matplotlib, and Seaborn to build a simple dashboard.

📂 PROJECT STRUCTURE

📄 Zomato-data.csv -> Dataset (upload separately)
💻 zomato_analysis.py -> Python script (code in notebook/script form)
📝 README.txt -> Documentation

⚙️ INSTALLATION & SETUP

1️⃣ Clone the repository or download the files.
👉 git clone <repo-url>
👉 cd zomato-data-analysis

2️⃣ Install dependencies.
👉 pip install pandas numpy matplotlib seaborn

3️⃣ Run the script.
👉 python zomato_analysis.py

4️⃣ If using Google Colab or Jupyter Notebook:
📌 Upload the dataset manually if it is not in the working directory.

📊 FEATURES & VISUALIZATIONS

🧹 Data Cleaning:
✅ Cleans rate column (removes “/5” and converts to float).
✅ Cleans approx_cost(for two people) column (removes commas, converts to float).
✅ Converts votes column to numeric.
✅ Drops rows with missing values in key columns.

📈 Dashboard Visualizations:
1️⃣ Restaurant Type Counts – Count of restaurants by type.
2️⃣ Total Votes by Restaurant Type – Which type of restaurant gets the most votes.
3️⃣ Top Restaurant(s) by Votes – Displays restaurant(s) with maximum votes.
4️⃣ Online Order Availability – Count of restaurants offering online orders.
5️⃣ Ratings Distribution – Histogram of restaurant ratings.
6️⃣ Preferred Cost for Two – Most common price points for couples.
7️⃣ Ratings vs Online Order – Boxplot showing if online orders influence ratings.
8️⃣ Heatmap: Restaurant Type vs Online Orders – Correlation between restaurant types and online ordering.

🖥️ REQUIREMENTS

🐍 Python 3.8 or above
📦 Libraries: pandas, numpy, matplotlib, seaborn

🚀 FUTURE IMPROVEMENTS

✨ Add interactive dashboards using Plotly, Dash, or Streamlit.
✨ Perform sentiment analysis on reviews.
✨ Predict restaurant ratings using machine learning.

🙏 ACKNOWLEDGMENTS

📊 Dataset: Zomato Bengaluru dataset (commonly used for EDA practice).
💡 Inspiration: Data Science projects in food-tech.
