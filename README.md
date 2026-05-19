# 📊 AI Job Market Pulse
### What Skills Actually Pay in 2026? A Data Analysis of 3,888 Job Postings

**By Sehaj Gill** | AI in Business @ ASU W.P. Carey | 
[LinkedIn](https://linkedin.com/in/sehajgill2402)

---

## 🎯 Project Overview

Everyone talks about which AI skills to learn. Nobody has actually 
analyzed which ones correlate with higher salaries and which are 
declining in value.

I analyzed **3,888 real AI/Data job postings** to answer four 
business questions that matter:

1. Which skills appear most in job postings?
2. Which skills command a salary premium above average?
3. Which job titles pay the most?
4. Which industries pay most for AI/Data talent?

---

## 🔑 Key Findings

| Metric | Finding |
|--------|---------|
| Jobs Analyzed | 3,888 postings |
| Average Salary | $108,296 |
| Salary Range | $43,500 — $225,000 |
| #1 Most Demanded Skill | Python (52.8% of postings) |
| #2 Most Demanded Skill | SQL (51.8% of postings) |
| Highest Salary Premium | PyTorch (+$16,134 above average) |
| Top Paying Industry | Transportation Equipment Manufacturing ($143,773) |
| Top Paying Title | Machine Learning Scientist ($148,083) |

---

## 📈 Visual Analysis

### Chart 1 — Skill Demand: Which Skills Appear Most?
![Skill Demand](chart1_skill_demand.png)

**Insight:** Python and SQL dominate at 52.8% and 51.8% respectively 
— appearing in more than half of all AI/Data job postings. Excel 
remains surprisingly strong at 47.6%, while specialized ML frameworks 
(PyTorch, TensorFlow) appear in under 10% of postings but command 
significant salary premiums.

---

### Chart 2 — Skill ROI Score: Which Skills Pay Above Average?
![Skill ROI](chart2_skill_roi.png)

**Insight:** Deep learning frameworks (PyTorch +$16K, TensorFlow 
+$11K) command the highest salary premiums. Python adds +$4,758 above 
average. Notably, Excel and Tableau pay *below* average — suggesting 
they are table-stakes skills expected without premium, not 
differentiators.

---

### Chart 3 — Top 15 Highest Paying Job Titles
![Top Titles](chart3_top_titles.png)

**Insight:** Machine Learning Scientist tops at $148,083 average. 
Business Data Analyst and Data Analyst I sit at $117,773 and $116,333 
— strong entry-level ceilings for analyst-track roles. The jump from 
Analyst to Scientist represents a ~$30K salary gap driven primarily 
by ML framework expertise.

---

### Chart 4 — Which Industries Pay Most?
![Industry](chart4_industry.png)

**Insight:** Internet industry pays $132,494 on average — second only 
to Transportation Equipment Manufacturing. Tech-adjacent industries 
(Computer Hardware & Software at $123,973, Financial Transaction 
Processing at $120,406) consistently outpay traditional sectors.

---

## 🛠️ Tools & Methods

| Tool | Purpose |
|------|---------|
| Python | Core analysis language |
| pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| matplotlib | Chart generation |
| seaborn | Visual styling |
| Google Colab | Development environment |

**Dataset:** Glassdoor Data Scientist Jobs 
([Kaggle](https://kaggle.com/datasets/andrewmvd/data-scientist-jobs))
— 3,888 job postings with salary estimates, job descriptions, 
company info, and industry classifications.

**Methodology:**
- Cleaned salary estimates by parsing Glassdoor ranges into min/max/avg
- Built regex skill extraction across 20 skills from job descriptions
- Calculated Skill ROI as salary premium vs dataset average
- Filtered industries and titles to minimum 5-10 postings for 
  statistical reliability

---

## 💡 Business Implications

**For job seekers:** Python and SQL are non-negotiable foundations. 
Adding Machine Learning skills creates a measurable salary premium. 
Excel alone does not differentiate — pair it with Python or ML.

**For hiring managers:** PyTorch/Deep Learning expertise commands a 
$16K premium — factor this into compensation benchmarking.

**For career switchers:** The Business Data Analyst title at $117,773 
is the highest-paying entry point into AI/Data without requiring deep 
ML expertise.

---

## 📁 Repository Structure

```
ai-job-market-pulse/
│
├── ai_job_market_pulse.ipynb   # Full analysis notebook
├── chart1_skill_demand.png     # Skill frequency chart
├── chart2_skill_roi.png        # Salary premium by skill
├── chart3_top_titles.png       # Top paying job titles
├── chart4_industry.png         # Industry salary breakdown
└── README.md                   # This file
```

---

## 🚀 How to Run

1. Open `ai_job_market_pulse.ipynb` in Google Colab
2. Download the dataset from 
   [Kaggle](https://kaggle.com/datasets/andrewmvd/data-scientist-jobs)
3. Upload `DataScientist.csv` when prompted
4. Run all cells in order

---

*Analysis by Sehaj Gill — AI in Business Student, ASU W.P. Carey 
School of Business*
*[LinkedIn](https://linkedin.com/in/sehajgill2402) | 
[GitHub](https://github.com/sehajgill24)*
