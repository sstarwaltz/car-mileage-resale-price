# car-mileage-resale-price
The Impact of Car Mileage on Second-Hand Car Resale Prices
# The Impact of Car Mileage on Second-Hand Car Resale Prices

**Freshman | Bioscience and Biotechnology Student | Python Beginner**

Hello! I am a freshman student in the Department of Bioscience and Biotechnology. This is my first Python data-analysis project. Through this project, I wanted to learn how Python can be used to explore real-world data.

---

## 1. My Question

For this project, I wanted to explore the relationship between a car's mileage and its resale price.

**Research question:**

Is there a relationship between the mileage of a car and its resale price?

汽車的行駛里程與二手車轉售價格之間是否存在關聯？

I chose this topic because I wanted to understand whether the distance a car has been driven is related to how much it can be sold for.

## 2. My Dataset

I used the **Vehicle Dataset: Used Cars Data from Websites** from Kaggle.

Dataset source: [Vehicle Dataset – Used Cars Data from Websites](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho)

The dataset contains information about used cars, including:

- `name`: Car name
- `year`: Manufacturing year
- `selling_price`: Resale price of the car
- `km_driven`: Distance driven by the car
- `fuel`: Fuel type
- `transmission`: Transmission type
- `owner`: Previous owner information

For my main analysis, I focused on `km_driven` and `selling_price` because these are the two variables related to my research question.

Dataset file: [`data/car_details.csv`](data/car_details.csv)

## 3. Python Tools I Used

I used **Google Colab** to read and analyze the dataset.

The Python libraries I used were:

- `pandas`: To read and organize the dataset.
- `matplotlib`: To create graphs and visualize the data.

Here is an example of the Python code used in my project:

```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_csv("data/car_details.csv")

print(df.head())

plt.scatter(df["km_driven"], df["selling_price"])
plt.xlabel("Kilometers Driven")
plt.ylabel("Selling Price")
plt.title("Car Mileage vs. Resale Price")
plt.show()
```

## 4. My Results

I created two figures in Google Colab to explore the data.

### Figure 1. Car Mileage vs. Resale Price

![Car Mileage vs. Resale Price](images/figure1.png)

This scatter plot compares the kilometers driven by each car with its selling price. Each point represents a car. It helps me observe how resale prices are distributed at different mileage levels and whether there is a possible relationship between the two variables.

### Figure 2. Additional Data Visualization

![Second Data Visualization](images/figure2.png)

This is my second figure from the data analysis. It provides another way to look at the used-car dataset and supports my exploration of the research question.

**My interpretation:**

The graphs help me explore the relationship between car mileage and resale price. However, mileage may not be the only factor related to a car's resale price. Other information, such as the car's manufacturing year, model, and condition, may also matter. Therefore, mileage alone may not explain every difference in resale price.

## 5. Three Pieces of Code I Can Explain

### A. Reading the dataset

```python
df = pd.read_csv("data/car_details.csv")
```

This command reads the CSV file and stores the data in a pandas DataFrame called `df`. A DataFrame is like a table with rows and columns.

### B. Selecting the columns

```python
df[["km_driven", "selling_price"]]
```

This code selects the `km_driven` and `selling_price` columns from the dataset. I used these two columns because they are the main variables in my research question.

### C. Creating a scatter plot

```python
plt.scatter(df["km_driven"], df["selling_price"])
```

This code creates a scatter plot. The `km_driven` values are shown on the x-axis, and the `selling_price` values are shown on the y-axis. Each dot represents one car in the dataset.

## 6. How I Used Generative AI

I used generative AI as a learning assistant while working on this project.

I asked AI to help me understand Python code, especially how to use pandas to work with the dataset and how to create a scatter plot with matplotlib.

AI explanations helped me understand what each part of the code does. I also reviewed the code and used the explanations to help me describe my own work.

## 7. What I Learned

Through this project, I learned how to:

- Read a CSV file using pandas.
- Understand and select columns in a DataFrame.
- Use data to explore a research question.
- Create graphs using matplotlib.
- Read and interpret a scatter plot.
- Explain basic Python code in my own words.
- Organize project files and present my work on GitHub.

This was my first experience using Python for data analysis. At first, some parts of the code were difficult for me to understand, but practicing and checking each step helped me learn. I hope to use Python for more data-analysis projects in the future.

---

## 8. My Colab Notebook

The Jupyter Notebook for this project is available here:

[`notebook/your_student_id.ipynb`](notebook/your_student_id.ipynb)

You can also add a public Google Colab link here if your notebook is shared online.

## 9. Project Demo Video

My project demonstration video is available here:

[`video/project_demo.mp4`](video/project_demo.mp4)

The video demonstrates my GitHub README, Python notebook, graphs, and selected code.

---

*Freshman Final Project | Introduction to Python | 2026*
