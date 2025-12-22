# ForestQuery — Global Deforestation Analysis (1990–2016)

This repository contains an analytical project exploring global deforestation trends using World Bank data from 1990 to 2016. The goal of the project is to understand how forest coverage has changed over time at the global, regional, and country levels, and to identify both areas of concern and areas showing improvement.

The analysis uses SQL to combine datasets, calculate forest‑area percentages, compare changes across years, and classify countries into forestation quartiles. The final report highlights global patterns, regional shifts, country‑level insights, and key focus areas for conservation efforts.

---

## Project Overview

- Integrates forest area, land area, and regional classification data  
- Builds a unified SQL view for analysis  
- Measures changes in forest area between 1990 and 2016  
- Identifies regions with the highest and lowest forest coverage  
- Highlights countries with the largest increases and decreases  
- Groups countries into quartiles based on forest percentage  
- Provides recommendations for future conservation focus  

---

## Key Questions Addressed❓

### **1. Global-Level Questions**
- What was the total forest area of the world in 1990?  
- What was the total forest area of the world in 2016?  
- How much forest area did the world lose between 1990 and 2016?  
- What was the percent change in global forest area?  
- Which country’s land area is closest in size to the total forest lost?

---

### **2. Regional-Level Questions**
#### **For 2016**
- What percentage of the world’s land area was forested?  
- Which region had the lowest forest percentage?  
- Which region had the highest forest percentage?

#### **For 1990**
- What percentage of the world’s land area was forested?  
- Which region had the highest forest percentage?  
- Which region had the lowest forest percentage?

#### **Comparative**
- How did each region’s forest percentage change from 1990 to 2016?  
- Which regions increased or decreased in forest coverage?

---

### **3. Country-Level Questions**

#### **Absolute Change**
- Which countries had the largest decrease in forest area (sq km)?  
- Which countries had the largest increase in forest area?

#### **Percent Change**
- Which countries had the largest percent decrease in forest area?  
- Which countries had the largest percent increase?

#### **Quartile Analysis (2016)**
- How many countries fall into each forest‑coverage quartile (Q1–Q4)?  
- Which countries are in the top quartile (Q4)?  
- How many countries have a higher forest percentage than the United States?

---

## Contents of This Repository
- SQL scripts used to generate all analyses  
- A unified SQL view (`forestation`)  
- Queries for global, regional, and country‑level comparisons  
- Quartile classification logic  
- Final report summarizing findings  

---

## Purpose

This project supports ForestQuery’s mission to raise awareness about global deforestation and to identify where conservation efforts can have the greatest impact.
