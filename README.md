# DSC563 - Visualization Work for Module 7

**Overview**:
- Author: Jeffrey Sirard (MBA student, class of 2027)
- Purpose: For Data Visualization (DSC-563)
- Instructor: Professor Michael McCarthy
- Structure: This README.md serves as a guide to this GitHub repository. The contents include evidence of coursework and context for the final Module 7 presentation in VoiceThread.
- Questions: Email jasirard@utica.edu.

**Background**:
- The purpose of this data visualization is to demonstrate skills learned in DSC-563 Module 7; The audience and questions are hypothetical.
- Assigned Student Group: C - Communicating Uncertainty
- Learning Objective: Visualization discussion and certification reflection.
- Intended audience: CDC’s High Obesity Program (HOP) leadership team.
- Question: Are we confident that these counties should receive intervention funding?

**Relevant Links**:
- Salesforce Profile (Badges): https://www.salesforce.com/trailblazer/li9vnk1vewz7wb4k3c
- GitHub Repository: https://github.com/jasirard/DSC563_M07
- GitHub Profile: https://github.com/jasirard
- Tableau Evidence URL: https://public.tableau.com/app/profile/jeffrey.sirard/viz/JSirard-M7-Tableau/XYPoint
- Tableau Profile: https://public.tableau.com/app/profile/jeffrey.sirard/vizzes

**Assessment Guidance**:

- All project files are located in this repository; Click to open each file

**File Directory & Evidence**:
- **JSirard-M7-Tableau.twbx**: Tableau packaged workbook used for CDC dataset analysis and final presentation.
- **PLACES_Local_Data_for_Better_Health,_County_Data,_2025_release_20261105.zip**: Compressed CDC "PLACES" dataset used for Module 7 analysis and Tableau visualization work; Same dataset used for previous modules.
- **DSC 563 Module 7 Presentation.pptx**: PowerPoint presentation used for DSC 563 Module 7 VoiceThread.
- **m7-certification.png**: Salesforce Trailhead badges obtained December 1st, 2026 by author.
- **m7-crosstab.png**: Crosstab to verify data against two selected counties (Hidalgo, TX & Wayne, MI).
- **m7-gantt-chart.png**: Modified Gantt chart inspired by course-required reading (Wilke, 2019, Chapter 16).
- **m7-gantt-chart-and-tooltip.png**: Modified Gantt chart with hover-over tooltip.
- **m7-gantt-chart-labels.png**: Modified Gantt chart with mark labels.
- **m7-hidalgo-TX-tooltip.png**: From county map; Used in Crosstab.
- **m7-rank-comparison-calculation.png**: Calculated field used in Tableau to show consequential analytical comparison.
- **m7-validation.png**: Result of consequential analytical comparison analysis.
- **m7-wayne-MI-tooltip.png**: From county map; Used in Crosstab.
- **m7-worcester-MA-tooltip.png**: From county map; Used to show improvement to base map visualization.
- **README.md**: This document!

**Dataset Summary** (CDC PLACES 2023):

_i. Basic Information_:
- Title: CDC PLACES 2023 County Data
- Columns: 22 
- Rows: 229,298 
- Units: Percentage (%)
  
_ii. Assessment/Handling of Null Values_: 
- LocationName is NULL on the national "US" summary row (LocationID = "59"). 
- Data_Value_Footnote_Symbol and Data_Value_Footnote are NULL on standard county rows and populated only where estimates are suppressed or based on partial state reporting 
- All calculated fields exclude missing values using NOT ISNULL([Data_Value]) and NOT ISNULL([LocationID]).
  
_iii. Data Preparation, Calculations, and Filters_:
- Excluded National Summary Row ([StateAbbr] != "US"): Prevents the U.S. total row from double-counting population or skewing county/state averages. 
- Isolated Prevalence Type ([DataValueTypeID] = "CrdPrv"): Separates crude prevalence from age-adjusted prevalence (AgeAdjPrv) so the two are never averaged together. 
- Deduplicated Population Denominator: Weighted rates multiply [Data_Value] * [TotalPop18plus] strictly within a single MeasureId and DataValueTypeID so TotalPop18plus is counted once per county rather than ~70+ times (i.e., dataset is long-form structure) 
- Population Classification: Categorized counties by TotalPopulation into Rural (<50k), Suburban (50k–250k), and Urban (>250k)
- Derived Measure: Calculated Estimated Obese Adults for population impact scatterplot using: Adult Population × (Obesity Prevalence ÷ 100).
- Null values treated as missing; Data for Pennsylvania and Kentucky are not available in the CDC PLACES 2023 dataset.
- Funding Priority Rank: Calculated field used to rank counties by their prevalence and population impact percentile; Used in consequential comparison discussion (see DSC 563 Module 7 Presentation in File Directory above).
  
_iv. Data Source and Reuse Information_:
   - Data source: Centers for Disease Control and Prevention (CDC). (2026). PLACES: Local Data for Better Health, County Data 2023 release [Dataset]. U.S. Department of Health and Human Services.
   - URL: https://data.cdc.gov/500-Cities-Places/PLACES-Local-Data-for-Better-Health-County-Data-20/h3ej-a9ec/about_data
   - Status: Last updated September 2026.
   - Reuse: Free public-domain access; Required attribution (credit CDC as the free source); No endorsement or alteration.
   - Note: Due to this dataset being model-based adult estimates, the CDC recommends against using this data to evaluate policies or programs and suggests avoiding time-series comparisons or rankings. In the case of this repository, the dataset is being used for educational purposes only.
