# 🧹 Data Wrangling with Pandas: Lecture Prep

Welcome, data explorers! Today we’re going to **clean, shape, and prepare data** so it’s ready for analysis. Think of this as tidying your digital workspace before diving into insights! ✨🧙‍♂️

---

## 1. What is Data Wrangling? 🧠✨

Data wrangling (or cleaning) is the process of **transforming raw data into a structured and usable format**.  

**Why it matters:**  
- Raw data is often messy: missing values, inconsistent formats, duplicates.  
- Clean data ensures **accurate analysis, meaningful visualizations, and reliable models**.  

**Key goals:**
- Handle missing or inconsistent data 🕵️‍♂️  
- Rename columns and standardize formats 📝  
- Filter and select relevant data 🎯  
- Transform data types for analysis ⚡  

> **Memory Trick:** Wrangling = taming wild data into obedient tables 🐴

---

## 2. Common Data Cleaning Tasks 🧹

### 2.1 Inspect Your Data
Before cleaning, explore your dataset to understand:
- The first few rows  
- Column names and data types  
- Summary statistics for numeric columns  
- Missing values in each column  



---

### 2.2 Handling Missing Data 💧
Missing data can bias results. Common strategies include:  
- Removing rows with missing values  
- Filling missing values with defaults, mean, or median  

**Memory Trick:** Missing data = holes in your table; fill or remove to keep the table sturdy 🕳️➡️🧱  


---

### 2.3 Renaming Columns & Standardizing
- Rename columns for readability  
- Standardize text: lowercase, trim spaces, fix typos  



---

### 2.4 Filtering & Selecting Data 🔍
Select relevant rows and columns for focused analysis.  

> **Memory Trick:** Filters = sieves for catching only the data you need 🧹



---

### 2.5 Transforming Data Types ⚡
Ensure columns have the correct type for calculations and plotting.  



---

### 2.6 Creating New Columns 🧩
Add derived features for richer insights.  



---

## 3. Long vs. Wide Data Formats 🔄

Data can be structured in two main ways:  

### 3.1 Wide Format
- Each variable has its **own column**  
- Each row represents an **observation**  
- Common in spreadsheets and survey results  

**Memory Trick:** Wide format = one row per subject, one column per variable 📊

### 3.2 Long Format
- Variables are **stacked into two columns**: one for the variable type, one for its value  
- Each observation may have **multiple rows**  
- Preferred for **grouping, aggregation, and plotting**  

**Memory Trick:** Long format = tidy and ready for analysis 🧹


**Tip:** Pivoting can convert between wide and long formats.  

---

## 4. Advanced Wrangling Tips 🧙‍♂️🔮
- Chain operations efficiently to save time  
- Preview changes often to avoid surprises  
- Keep a **copy of raw data** before making transformations  

---


## 5. Student Checklist ✅
- [ ] Inspect data for missing or inconsistent values  
- [ ] Handle missing data appropriately  
- [ ] Rename and standardize columns  
- [ ] Filter and select rows/columns for analysis  
- [ ] Transform data types as needed  
- [ ] Create new columns to enrich data  
- [ ] Convert between long and wide formats  
- [ ] Keep raw data separate from cleaned data  

---

## 6. Learning Outcomes 🎯

By the end of this session, you will be able to:  
- Identify and handle missing or inconsistent data  
- Clean and standardize datasets for analysis  
- Filter and transform data efficiently  
- Create new features to enrich your dataset  
- Understand and convert between long and wide formats  
- Prepare datasets ready for visualization, aggregation, and modeling  

> **Takeaway:** Wrangling is the foundation of all analysis — clean, tidy, and well-structured data is like a clean canvas, ready for the masterpiece of insights! 🎨