# Project Title
FIFA 21 Player Data Cleaning & Transformation Project

**Project Objective**

To clean and transform a raw, messy FIFA 21 player dataset into a structured, analysis-ready format using Excel. This project demonstrates proficiency in data wrangling, text manipulation, and data type standardization.

**Dataset Characteristics**

Source: FIFA 21 raw player data

**Cleaning & Transformation Tasks**

**1.** Data Type Standardization
- Height/Weight: Convert "170cm" → 170 (numeric), "72kg" → 72 (numeric)

- Currency Values: Transform "€103.5M" → 103500000, "€560K" → 560000 (integers)

- Date Parsing: Split "Jul 1, 2004" into separate Year, Month, Day columns


**2.** Text Data Cleaning
- Hits Column: Remove newline characters; convert "1.6K" → 1600

- Club Names: Clean extra characters ("\n\n\n\nFC Barcelona" → "FC Barcelona")

- Skill Ratings: Extract numeric values from "5 ★" → 5


**3.** Column Restructuring
- Team Separation: Extract clean team names from formatted text

- Contract Parsing: Create separate Contract_Start and Contract_End columns

- Position Standardization: Ensure consistent formatting for player positions

**4.** Symbol Removal & Formatting
- Euro Symbols: Remove € from currency columns

- Unit Removal: Extract numeric values from "170cm", "72kg"


**Text Functions**
- TRIM(), CLEAN(): Remove whitespace and non-printable characters

- SUBSTITUTE(): Replace symbols (€, ★, M, K, cm, kg)

- LEFT(), RIGHT(), MID(): Extract specific text segments

- FIND(): Locate character positions for splitting



**Tools**
- Primary: Microsoft Excel (Formulas, Find & Replace, Text to Columns)

- Validation: Conditional Formatting, Data Validation rules



**Project Value:**

Showcases ability to take messy, real-world data and transform it into a clean, structured format suitable for analysis—a critical skill for any data-related role.
