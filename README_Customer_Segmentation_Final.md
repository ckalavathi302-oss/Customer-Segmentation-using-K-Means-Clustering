# Customer Segmentation using K-Means Clustering

## 📘 Abstract
This project demonstrates how **K-Means Clustering** can be used for **customer segmentation** based on purchasing behavior using the **Mall Customers Dataset** from Kaggle. The aim is to group customers with similar spending patterns, helping businesses personalize marketing strategies and improve decision-making.

## 📊 Dataset Information
- **Source:** [Kaggle - Mall Customers Dataset](https://www.kaggle.com/vjchoudhary7/customer-segmentation-tutorial-in-python)
- **Attributes:**
  - `CustomerID`: Unique identifier for each customer
  - `Gender`: Male or Female
  - `Age`: Customer’s age
  - `Annual Income (k$)`: Yearly income in thousand dollars
  - `Spending Score (1–100)`: Score assigned by the mall based on customer spending patterns
- **Size:** 200 rows × 5 columns

## ⚙️ Project Workflow
1. **Data Preprocessing** – Handle missing values, select relevant numerical features, and normalize data.
2. **Exploratory Data Analysis (EDA)** – Visualize relationships between age, income, and spending score.
3. **Choosing the Optimal K** – Use **Elbow Method** and **Silhouette Score** to find the best number of clusters.
4. **Model Building** – Apply the **K-Means Clustering** algorithm to form meaningful groups.
5. **Visualization** – Scatter plots showing customer clusters and centroids.
6. **Interpretation** – Analyze each cluster’s spending pattern and business value.

## 🧮 Mathematical Explanation
K-Means minimizes the **Within-Cluster Sum of Squares (WCSS)** to form clusters.

### **1. Euclidean Distance**
\[ d(x_i, c_j) = \sqrt{\sum_{k=1}^{n} (x_{ik} - c_{jk})^2} \]

### **2. Centroid Update**
\[ c_j = \frac{1}{n_j} \sum_{i=1}^{n_j} x_i \]

### **3. Objective Function**
\[ J = \sum_{j=1}^{K} \sum_{i=1}^{n_j} ||x_i - c_j||^2 \]

Iterations continue until centroids stabilize or the difference between consecutive iterations is minimal.

## 📈 Evaluation
- **Elbow Method:** Determines the optimal number of clusters by plotting WCSS.
- **Silhouette Score:** Measures how well samples are clustered with respect to their own cluster versus others.
- **Chosen K Value:** 5 clusters

## 💡 Results and Insights
The model successfully divided customers into 5 distinct groups based on their annual income and spending scores:
- Cluster 1: Low income, low spending
- Cluster 2: High income, high spending
- Cluster 3: Moderate income, balanced spending
- Cluster 4: High income, low spending
- Cluster 5: Low income, high spending

These insights help businesses target specific customer groups — for example, rewarding loyal high spenders or engaging low spenders through discounts and promotions.

## 🎯 Conclusion
K-Means clustering is an effective method for understanding customer behavior. It provides actionable insights that assist in marketing optimization, personalized engagement, and customer retention strategies.

## 👩‍💻 Author
**Elavarasi Chinnadurai**  
Department of Agriculture Engineering  
Passionate about Data Science, AI, and Business Analytics
