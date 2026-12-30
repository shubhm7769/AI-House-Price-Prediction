# AI-Based House Price Prediction Dashboard

> **Turning Data into Better Real Estate Decisions**

This project explores **100,000 residential houses** across **10 major Indian cities** and visualizes them in an interactive **Power BI dashboard** (`Ai house prediction.pbix`). It helps people understand what makes a house more expensive or affordable, and compares **actual house prices** with **AI-predicted prices**.

---

## What This Project Does

In simple words, this project answers two big questions:

1. **What affects house prices in India?** (City, area size, locality, age of the house, distance from the city center, etc.)
2. **How well can an AI model predict house prices?** (By comparing actual prices against predicted prices in a clean dashboard.)

---

## What Is Inside This Folder?

| File Name | What It Is |
|---|---|
| `Ai house prediction.pbix` | The **Power BI Desktop dashboard** (2 pages, interactive charts and filters). |
| `train.csv` | **80,000 houses** with full details **and** their actual prices (used to study the data and train a model). |
| `test.csv` | **20,000 houses** with full details, **without** prices (used to test predictions). |
| `sample_submission.csv` | An example file showing how final predictions should be saved (`Property_ID` and `Price_INR_Lakhs`). |
| `metaData.csv` | A short guide explaining every column in the dataset. |
| `Screenshot 2026-12-30 *.png` | **5 dashboard screenshots** embedded and explained below. |
| `README.md` | This project guide. |

> **Note:** The actual Python code that trained the AI model is not in this folder yet. The model's prediction results (`prediction_results` table) are saved directly inside `Ai house prediction.pbix`.

---

## About the Power BI Dashboard

The file `Ai house prediction.pbix` is a **1920 × 1080** interactive report with **2 pages**. You can click on charts or use dropdown filters to explore the data easily.

### Page 1: `Normal overview` (Market Exploration)
This page helps you explore the **80,000 training houses**:
- **6 Summary Cards:** Total Properties, Average Price, Median (Middle) Price, Average Area, Average BHK, and Average Bathrooms.
- **6 Dropdown Filters:** City, Property Type, BHK, Locality Type, Furnishing Status, and Parking.
- **9 Charts:**
  - Average house price by **City**, **BHK**, **Property Type**, **Locality Type**, and **Furnishing Status**
  - Number of properties in each **City**
  - Share of **Property Types** and **Furnishing Status** (donut charts)
  - **Super Area vs. House Price** (scatter plot showing how bigger area raises price)

### Page 2: `House Dashboard` (Main Landing Page — AI Predictions)
This page combines the house overview with **AI model results**:
- **Summary Cards:** Total Properties, Average Actual Price, Average Predicted Price, Total Actual & Predicted Price (Sum), plus model accuracy scores (**MAE**, **RMSE**, **R² Score**).
- **4 Dropdown Filters:** BHK, City, Furnishing Status, and Property ID.
- **5 Charts:**
  - **Actual Price vs. Predicted Price** for the top 10 properties (bar chart)
  - **Actual Price vs. Predicted Price** overall comparison (scatter plot)
  - **Total Carpet Area by City**
  - **Average Price by BHK**
  - **Property Count by Property Type** (donut chart)

### Live Model Results (from `House Dashboard`)

| Card / Score | Value on Dashboard | Simple Meaning |
|---|---:|---|
| **Total Properties** | `80K` | Total houses in the training dataset (`train.csv`). |
| **Average Actual Price** | `142.79` Lakhs | Average real sale price across the evaluated houses. |
| **Average Predicted Price** | `144.41` Lakhs | Average price predicted by the AI model (very close to actual!). |
| **Sum of Actual Price** | `2.28M` Lakhs | Combined total of actual prices in the evaluated predictions table. |
| **Sum of Predicted Price** | `2.31M` Lakhs | Combined total of predicted prices in the evaluated predictions table. |
| **MAE** (Mean Absolute Error) | `34.01` Lakhs | On average, the AI prediction is off by about **₹34.01 Lakhs**. **Lower is better.** |
| **RMSE** (Root Mean Squared Error) | `70.32` Lakhs | Like MAE, but penalizes big errors more heavily (higher because of luxury outliers). **Lower is better.** |
| **R² Score** | `0.78` | The model explains about **78%** of the changes in house prices. Closer to **1.0** is better. |

---

## Dashboard Screenshots & Simple Explanation

Below are all **5 screenshots** from the **House Dashboard** page, with a simple explanation of what each visual is, why it is used, and what it does.

### 1. Full Power BI Dashboard (`House Dashboard`)

![Full AI-Based House Price Prediction Dashboard](Screenshot%202026-12-30%20215801.png)

- **What it is:** The complete main screen of the **AI-Based House Price Prediction** dashboard in Power BI.
- **Why it is used:** To put all important numbers, filters, and charts in one place so anyone can understand the housing market and check AI model performance at a single glance.
- **What it shows / does:**
  - Across the top, green **KPI cards** show key numbers like `Total Properties (80K)`, `Average Actual Price (142.79)`, `Average Predicted Price (144.41)`, `Sum of Actual Price (2.28M)`, `Sum of Predicted Price (2.31M)`, `MAE (34.01)`, `RMSE (70.32)`, and `R² Score (0.78)`.
  - In the middle, **4 dropdown filters** (`BHK`, `City`, `Property_ID`, `Furnishing_Status`) let you slice the dashboard interactively.
  - Around the filters, **5 charts** compare total area by city, property types, average price by BHK, and how closely AI predictions match real prices.

---

### 2. Carpet Area SqFt By City (Bar Chart)

![Carpet Area SqFt By City](Screenshot%202026-12-30%20231033.png)

- **What it is:** A vertical **clustered column (bar) chart** showing total usable interior area (`Carpet_Area_SqFt`) for each of the 10 cities.
- **Why it is used:** To quickly compare how much total residential floor space exists in each city and verify that the dataset is well balanced across locations.
- **What it shows / does:** Every city has nearly the same total carpet area — ranging from **Bangalore (8.70M sq.ft., highest)** and **Chennai (8.68M sq.ft.)** down to **Pune (8.29M sq.ft., lowest)**. This tells us no single city dominates the dataset in size or count.

---

### 3. Actual Price & Predicted House Price (Scatter Plot)

![Actual Price vs Predicted House Price Scatter Plot](Screenshot%202026-12-30%20231046.png)

- **What it is:** A **scatter plot** where every green dot represents a house — the **horizontal axis (X)** is the **Actual Price** (₹ Lakhs) and the **vertical axis (Y)** is the **Predicted Price** (₹ Lakhs).
- **Why it is used:** To visually check **how accurate the AI model is across all price ranges**. If predictions were 100% perfect, all dots would sit on a straight diagonal line.
- **What it shows / does:**
  - Most houses priced between **₹0 and ₹1,000 Lakhs** form a clear upward band, meaning the model tracks normal and mid-to-premium house prices reasonably well (`R² = 0.78`).
  - For very expensive **luxury outliers** above **₹1,000 Lakhs** (even up to **₹3,000+ Lakhs**), the dots sit well below the diagonal — meaning the model tends to **under-predict** ultra-luxury homes. That is also why `RMSE (70.32)` is much higher than `MAE (34.01)`.

---

### 4. Actual Price and Predicted Price by Property (Comparison Chart)

![Actual Price and Predicted Price by Property](Screenshot%202026-12-30%20231055.png)

- **What it is:** A **side-by-side column chart** comparing **Actual Price** (green bar) and **Predicted Price** (blue bar) for **10 individual houses** (`PROP-099909` to `PROP-099912`).
- **Why it is used:** Overall average scores can hide mistakes on single houses. This chart lets you zoom in and check individual house predictions one by one.
- **What it shows / does:**
  - For most of these 10 houses, the blue (predicted) bar is very close to the green (actual) bar.
  - On higher-priced examples like `PROP-099909`, the model predicts slightly lower than the real price; on smaller ones like `PROP-099965` and `PROP-099912`, it predicts slightly higher.
  - *(Note: The chart uses a `Top 10` filter on `Property_ID`, which selects the 10 highest ID numbers in the `PROP-0999xx` range.)*

---

### 5. Property ID By Property Type (Donut Chart)

![Property ID By Property Type Donut Chart](Screenshot%202026-12-30%20231106.png)

- **What it is:** A **donut chart** breaking down all **80K** properties in the dataset by their **Property Type**.
- **Why it is used:** To show the **mix/composition** of house types in one simple visual and check whether the data is evenly balanced or skewed toward one type.
- **What it shows / does:** All 4 property types have almost an exact **25% share** each:
  - **Apartment:** `20.05K` (`25.06%`)
  - **Villa:** `20.03K` (`25.04%`)
  - **Builder Floor:** `20.02K` (`25.03%`)
  - **Independent House:** `19.9K` (`24.87%`)
  This confirms the dataset gives equal representation to every home type.

---

## About the Dataset (Simple Summary)

- **Total houses:** `100,000` (`80,000` in train + `20,000` in test)
- **Clean data:** No blank/missing values and no duplicate rows
- **No overlap:** Every house has a unique ID (`PROP-000000` to `PROP-099999`)
- **Price range (Train):** From **₹2.77 Lakhs** to **₹3,334.92 Lakhs** (~₹33.35 Crore)
  - **Average price:** **₹142.61 Lakhs** (~₹1.43 Crore)
  - **Middle (Median) price:** **₹96.60 Lakhs**
  *(The average is higher than the middle value because a few luxury houses cost ₹10 Crore or more.)*

### What Each Column Means

| Column | Simple Meaning | Example Values |
|---|---|---|
| `Property_ID` | Unique ID for each house | `PROP-005003` |
| `City` | City where the house is located | 10 Indian cities |
| `Locality_Type` | Type of neighborhood | `Affordable`, `Mid-Range`, `Premium` |
| `Property_Type` | Style of home | `Apartment`, `Builder Floor`, `Independent House`, `Villa` |
| `BHK` | Number of bedrooms | `1` to `6` |
| `Bathrooms` | Number of bathrooms | `1` to `6` |
| `Super_Area_SqFt` | Total built-up area (sq.ft.) | `16` to `4,503` sq.ft. |
| `Carpet_Area_SqFt` | Actual usable inside area (sq.ft.) | `12` to `3,578` sq.ft. |
| `Floor_Number` | Which floor the house is on | `0` to `43` |
| `Total_Floors` | Total floors in the building | `1` to `44` |
| `Age_of_Property` | How old the house is (in years) | `0` to `39` years |
| `Furnishing_Status` | Is it furnished? | `Furnished`, `Semi-Furnished`, `Unfurnished` |
| `Parking` | Has parking? (`1` = Yes, `0` = No) | `65%` have parking |
| `Lift_Available` | Has a lift? (`1` = Yes, `0` = No) | `95%` have a lift |
| `Gated_Community` | Inside a gated society? (`1` = Yes, `0` = No) | `55%` are gated |
| `Distance_to_Metro_km` | Distance to the nearest metro station | `0` to `11.6` km |
| `Distance_to_City_Center_km` | Distance to the city center | `0` to `25.4` km |
| `Price_INR_Lakhs` | **Target:** House sale price in ₹ Lakhs | Only in `train.csv` |

---

## Main Insights (What the Data Shows)

### 1. City Makes the Biggest Difference
Houses in **Mumbai** cost nearly **5× more** on average than houses in **Jaipur**.

| City | Average Price | Middle (Median) Price | Avg Price per Sq.Ft. |
|---|---:|---:|---:|
| **Mumbai** | ₹308.91 Lakhs | ₹232.54 Lakhs | ₹20,164 |
| **Delhi** | ₹227.00 Lakhs | ₹170.18 Lakhs | ₹14,911 |
| **Bangalore** | ₹151.24 Lakhs | ₹113.97 Lakhs | ₹9,865 |
| **Pune** | ₹133.32 Lakhs | ₹99.56 Lakhs | ₹8,719 |
| **Chandigarh** | ₹126.94 Lakhs | ₹95.97 Lakhs | ₹8,331 |
| **Chennai** | ₹123.16 Lakhs | ₹92.82 Lakhs | ₹8,010 |
| **Hyderabad** | ₹115.11 Lakhs | ₹85.80 Lakhs | ₹7,592 |
| **Kolkata** | ₹99.40 Lakhs | ₹74.70 Lakhs | ₹6,466 |
| **Ahmedabad** | ₹76.15 Lakhs | ₹56.73 Lakhs | ₹4,954 |
| **Jaipur** | ₹63.00 Lakhs | ₹46.47 Lakhs | ₹4,150 |

### 2. Locality Type Strongly Changes Both Size & Price
| Locality Type | Share of Houses | Average Size | Average Price |
|---|---:|---:|---:|
| **Premium** | 25% | 2,201 sq.ft. | **₹284.77 Lakhs** |
| **Mid-Range** | 50% | 1,298 sq.ft. | **₹115.45 Lakhs** |
| **Affordable** | 25% | 850 sq.ft. | **₹56.52 Lakhs** |

A **Premium** home costs about **5× more** overall than an **Affordable** home — both because it is larger and because every square foot costs nearly **2× more**.

### 3. Bigger Area = Higher Price
- **Super Area** and **Carpet Area** have the strongest link with house price (bigger home, much higher price).
- Usable carpet area is always **65% to 85%** of the total super area.

### 4. Older Houses and Farther Houses Cost Less
- **Property Age:** Newer homes (`0–5` years old) average **₹10,666/sq.ft.**, while older homes (`31–39` years old) drop to **₹7,892/sq.ft.** (about **26% lower**).
- **City Center Distance:** Homes within `3 km` of the city center average **₹11,148/sq.ft.**, while homes more than `15 km` away drop to **₹7,662/sq.ft.** (about **31% lower**).

### 5. Some Features Barely Change the Average Price
In this dataset, average prices stay almost the same across:
- **Property Type:** All 4 types average between `₹141.5L` and `₹143.5L`.
- **Furnishing:** Furnished, Semi-Furnished, and Unfurnished all average between `₹141.5L` and `₹143.9L`.
- **BHK:** 1 BHK to 6 BHK all average between `₹141.6L` and `₹146.3L`.
- **Metro Distance & Amenities:** Parking, Lift, Gated Community, and Metro distance make only a very small difference to the overall average price.

---

## Good to Know (About the Data)

This looks like a **synthetic (computer-generated) practice dataset**, not real market listings. A few signs of that:
- Some **Villas** and **Independent Houses** are listed above the 5th floor (over half of them).
- A small number of homes have unusually tiny areas (down to `16 sq.ft.` in train and `6 sq.ft.` in test).
- House **size (`Super_Area_SqFt`)** is not tied to **BHK** (for example, a 1 BHK can be over `3,000 sq.ft.`).

Still, it is a great clean dataset for learning **data analysis, visualization, and machine learning**.

---

## How to Open & Use This Project

### Open the Dashboard
1. Install **Power BI Desktop** (Windows).
2. Double-click **`Ai house prediction.pbix`**.
3. Start on **`House Dashboard`** to see AI predictions, or switch to **`Normal overview`** to explore the housing data.
4. *(If Power BI asks for the data file path when refreshing, update it to your local `train.csv`.)*

### Quick Check Using Python
```python
import pandas as pd

train = pd.read_csv("train.csv")
test = pd.read_csv("test.csv")

print("Train size:", train.shape)
print("Test size:", test.shape)
print("Average price (₹ Lakhs):", round(train["Price_INR_Lakhs"].mean(), 2))
```

---

## Easy Ideas to Make This Project Even Better

- **Add the Python/ML notebook** to this folder so anyone can see how the predictions were made.
- **Improve accuracy on luxury houses:** The scatter plot shows under-prediction above ₹1,000 Lakhs — using a `log` transform on price during training can help fix that.
- **Improve one chart on `Normal overview`:** Change *"Average House Price by Locality Type"* from a 100% stacked bar chart to a normal bar/column chart so the big gap (`₹285L` vs `₹115L` vs `₹57L`) is easy to see.
- **Add clear titles** to the 4 dropdown filters on `House Dashboard` (currently blank).
- **Connect the two tables (`train` and `prediction_results`)** by `Property_ID` so filters on `House Dashboard` update both sets of charts together.
- **If training a new ML model:** Focus mainly on `City`, `Locality_Type`, `Super_Area_SqFt`, `Carpet_Area_SqFt`, `Age_of_Property`, and `Distance_to_City_Center_km`.
