# 🧾 CNPJ Data Analysis with PySpark

*A Big Data project using Brazilian company registry data*

This project demonstrates how to use **Apache Spark with Python** to process and analyze large-scale data from Brazil’s national company registry (CNPJ), made available by the **Receita Federal** (Brazilian IRS).

📊 Developed by **Nowa Analytics**, a data consulting firm focused on scalable analytics and AI solutions.

---

## 📌 Project Overview

The original dataset contains more than **40 million CNPJ records**, covering Brazilian companies, their establishments, and partners. To make it manageable and memory-safe for this project, we extracted a **10% sample (\~4 million records)**.

The project focuses on:

* Loading and processing large datasets with **PySpark**
* Understanding and manipulating **partitioned data**
* Exploring and analyzing real-world company data
* Learning about **Spark DataFrames** and **Big Data file formats**

---

## 🗃️ About the Dataset

* **Source**: [Receita Federal do Brasil - CNPJ](https://dados.gov.br/dados/conjuntos-dados/cadastro-nacional-da-pessoa-juridica---cnpj)
* **Original Format**: Partitioned `.CSV` and `.DBF` files
* **Categories**:

  * **Empresas** (Company core data)
  * **Estabelecimentos** (Physical establishments and branches)
  * **Sócios** (Business partners)

> 🔎 Note: The full dataset is partitioned by type and region. In this project, we simulate similar partitioning strategies using Spark.

---

## 🎯 Objectives

* ✅ Learn how to use **Python with Apache Spark**
* ✅ Explore the **Spark DataFrame API**
* ✅ Perform **data cleaning**, **transformation**, and **aggregation**
* ✅ Work with **partitioned files** for scalable processing
* ✅ Export data in formats commonly used in Big Data projects (e.g., Parquet)

---

## ⚙️ Technologies and Tools

* Python 3.9+
* Apache Spark (via PySpark)
* Pandas, NumPy
* Jupyter Notebooks
* Hadoop-compatible file formats: CSV, Parquet
* Google Colab or local Spark setup

---

## 📁 Project Structure

```
📦 cnpj-bigdata-spark
│
├── data/                  # Sample datasets (or link to source)
├── notebooks/             # Jupyter notebooks with step-by-step analysis
├── src/                   # Python scripts for ETL and Spark jobs
│   ├── load_data.py
│   ├── transform_data.py
│   └── save_outputs.py
├── docs/                  # Additional documentation and diagrams
├── README.md              # This file
└── requirements.txt       # Python dependencies
```

---

## 🚀 How to Run

1. **Clone the repository:**

```bash
git clone https://github.com/yourusername/cnpj-bigdata-spark.git
cd cnpj-bigdata-spark
```

2. **Install the dependencies:**

```bash
pip install -r requirements.txt
```

3. **Set up PySpark:**

If you're using **Google Colab**, install Spark:

```python
!apt-get install openjdk-11-jdk-headless -qq > /dev/null
!wget -q https://downloads.apache.org/spark/spark-3.4.0/spark-3.4.0-bin-hadoop3.tgz
!tar xf spark-3.4.0-bin-hadoop3.tgz
!pip install -q findspark
```

4. **Open the notebooks** in `notebooks/` and follow the step-by-step guide.

---

## 📊 Sample Insights

* Number of active companies by state
* Most common economic activities (CNAEs)
* Distribution of company sizes (MEI, LTDA, SA)
* Partner demographics (age, country of origin)

---

## 🧠 Key Learnings

* Spark handles large volumes of data efficiently through **lazy execution** and **distributed processing**.
* Partitioning is essential for working with very large datasets and optimizing performance.
* Exporting data in **Parquet** format is ideal for scalable analytics pipelines.

---

## 🏢 About Nowa Analytics

**Nowa Analytics** is a boutique data consultancy focused on Big Data, Artificial Intelligence, and Data Architecture. We help organizations turn data into insights using modern, scalable tools and methodologies.

📍 Operating in São Paulo, Madrid, and London
🌐 [nowaanalytics.com](http://nowaanalytics.com) *(replace with actual site)*

---

## 📬 Contact

* 📧 [contact@nowaanalytics.com](mailto:contact@nowaanalytics.com)
* 💼 LinkedIn: [Nowa Analytics](https://linkedin.com/company/nowaanalytics)

---

Would you like me to include GitHub badges (e.g., Python version, Spark version), a sample image of visualizations, or license info?
