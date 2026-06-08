# 🗺️ Dataf Cleaner

A powerful, intelligent tool for cleaning and standardizing Nigerian Local Government Area (LGA) names using fuzzy matching and reference data. Perfect for data cleaning tasks involving messy Nigerian location data.

## 🎯 Overview

This tool solves a common problem in data processing: **inconsistent and messy LGA names**. Different data sources might spell the same LGA differently (e.g., "Ikeja", "IKEJA", "Ikeja LGA", "Ikeja Local Government"). This package automatically cleans and standardizes these variations using:

- **Reference mode**: Matches against the official list of all 774 Nigerian LGAs
- **Dynamic mode**: Builds standards on-the-fly when reference data isn't available
- **Fuzzy matching**: Handles typos, abbreviations, and formatting variations

## ✨ Features

- 🔍 **Intelligent Matching** - Uses fuzzy matching (60% similarity threshold by default)
- 📚 **Reference Data Support** - Works with official LGA lists
- 🎯 **State-Aware Cleaning** - Can limit matches to specific states
- 🔄 **Fallback Mode** - Works even without reference data
- 🧹 **Automatic Normalization** - Handles case, punctuation, spacing, and common words
- 📊 **Pandas Integration** - Works directly with pandas Series/DataFrames
- ⚡ **Efficient Processing** - Processes unique values to avoid redundant operations

## What It Does

Turns this:
```python
["Ikeja", "IKEJA LGA", "Ikeja Local Govt", "Eti-Osha", "Alimosho"]

into this

["Ikeja", "Ikeja", "Ikeja", "Eti-Osa", "Alimosho"]

## 💻 Installation

### Prerequisites
```bash
pip install pandas difflib openpyx

