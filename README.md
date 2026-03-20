# 📊 Automated 360° Review Deck Generator

![Data Transformation](images/boring_to_something.png)

## 🚀 Overview
Transforming raw performance data into executive-ready presentations usually takes hours of manual data entry, charting, and formatting. This project automates the entire pipeline. 

Using **Python, Pandas, and python-pptx**, this script ingests raw 360-degree review data from an Excel spreadsheet, calculates complex category-based rankings, and instantly renders a consolidated, pixel-perfect PowerPoint Master Deck. 

**From messy rows to board-ready slides in seconds.**

---

## ✨ Key Features
* **Intelligent Data Parsing & Ranking:** Automatically groups employees into 'Senior' and 'Junior' categories, applying tailored ranking logic (Competition-style for Juniors, Sequential for Seniors).
* **Native PowerPoint Charting:** Does not just paste static images. The script builds native `python-pptx` clustered column charts directly in the slides, complete with custom series coloring and formatted data labels.
* **Dynamic Text Injection:** Automatically calculates and injects overall scores, category averages, top strengths, and areas for growth directly into the slide text boxes.
* **Layout Consistency & Avatars:** Utilizes a pre-designed master template to maintain brand guidelines, automatically managing layout boundaries, legend spacing, and generating placeholder avatars for each employee.
* **Scalable Output:** Processes the entire company roster in a single loop, compiling everyone into one heavily structured Master Deck rather than scattering dozens of loose files.

---

## 📸 Output Showcase

### 1. The Executive Slide
Clean, perfectly aligned, and data-rich. The charts feature floating data labels, prevented legend overlap, and precise scaling.
![Final Output Example](images/output_example.png)

### 2. The Scale of Automation
Why make one when you can make them all? The pipeline effortlessly processes bulk data, maintaining layout integrity across the entire master presentation.
![Before and After Scale](images/before_after.png)

---

## 🛠️ Tech Stack
* **Python 3.x**
* **Pandas:** Data manipulation, aggregation, and ranking logic.
* **NumPy:** Dummy data simulation and randomization.
* **python-pptx:** Deep XML manipulation for native PowerPoint slide and chart rendering.

---

## 📂 Project Structure
The pipeline is contained within `360_review.ipynb` and is divided into four optimized stages:
1. **Data Generator:** Simulates a realistic corporate dataset and exports it to `.xlsx`.
2. **Data Sanitization & Ranking:** The "Brain" of the operation. Cleans the data, balances category distributions, and pre-calculates the distinct ranking metrics.
3. **Individual Report Engine:** Iterates through the sanitized dataset to generate standalone `.pptx` files for each employee.
4. **Master Consolidation Engine:** Assembles the entire company's data into a single, unified Master Deck.

---

## ⚙️ How to Run
1. Clone the repository.
2. Ensure you have the required libraries installed: `pip install pandas numpy python-pptx`
3. Place your base presentation template (`360 Deck.pptx`) in the root directory.
4. Run the cells in `360_review.ipynb` sequentially. 
5. Find your generated master presentation in the root directory and individual files in the `Output_Reports/` folder!