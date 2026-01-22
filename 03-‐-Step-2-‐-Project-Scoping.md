# EVGA Team - Project Scoping Document

**Team Members:** Anh Duy • Guilhem Dupuy • Edgar Demeude • Vincent ABCD  
**Program:** M2 Data Visualization – Lyon 1 University  
**Date:** November 12, 2025  

---

## 1. Problem Statement – What Problem Are We Addressing?


While the carbon footprint of Artificial Intelligence is widely discussed, its **water footprint** remains a critical "blind spot." Data centers consume massive amounts of freshwater for direct cooling (Scope 1) and rely on water-intensive electricity generation (Scope 2). This issue is particularly acute in Africa, a continent facing severe water scarcity yet undergoing rapid digital infrastructure expansion. There is currently no interactive tool that allows stakeholders to explore the trade-offs between AI performance (e.g., GPT-4 vs. Llama-3) and local water scarcity. Our project addresses the need to **make invisible environmental costs tangible**, transforming abstract metrics like "Water Usage Effectiveness" (WUE) into actionable insights for decision-makers and researchers.

---

## 2. Target Audience and Key Tasks

### Target Audience
Our visualization is designed for:
- Green IT Researchers and Environmental Policymakers operating in Africa.
- **Researchers and students in Artificial Intelligence and sustainability**, who want to better understand and quantify the environmental footprint of AI infrastructures.  
- **Individual IA users** currious to understand more about environmental impact of the tools they use almost everyday


### Key Tasks (based on Munzner’s Typology)

1. Discover (Explore): Identify geographical "hotspots" where AI infrastructure puts the most pressure on local water resources.

- Why important? It allows policymakers to visualize regional disparities that are hidden in global averages, such as the high water cost in steppe climate regions compared to the global average.

2. Lookup (Search): Compare the water cost of specific LLM models (e.g., Llama-3-70B vs. GPT-4) for standardized tasks.

- Why important? It concretizes the impact of model selection. For example, showing that writing a 10-page report with GPT-4 consumes ~60 liters of water vs. 0.7 liters for Llama-3 provides a striking metric for awareness.

3. Correlate (Analyze): Understand the relationship between a country's energy mix (e.g., Hydro vs. Coal) and its indirect water consumption (Scope 2).

- Why important? It reveals that low carbon emissions do not always mean low water usage (e.g., hydroelectricity is low-carbon but extremely water-intensive).

---

## 3. Data Sources
### List of sources, interest, limits, and backup plan.
### Primary Source:
- **Dataset**: A Water Efficiency Dataset for African Data Centers (Shumba et al., NeurIPS 2024).
- **Source:** [HuggingFace](https://huggingface.co/datasets/masterlion/WaterEfficientDatasetForAfricanCountries/blob/main/water_efficiency_dataset_card.md)  
- **Interest**: This is the first-of-its-kind dataset providing hourly estimates of onsite (cooling) and offsite (electricity generation) water usage for 41 African countries. It directly links climate zones to WUE.
- **Limits**: The data is sometimes aggregated at the national level or by climate region, lacking specific geolocation of individual data centers. Differences in measurement frequency and granularity between cities, no latidude & longitude coordinates for visual representation. Some african countries aren't represented in this dataset, and the data accuracy varies amongst countries.
- **Content:**
  - Weather Data: Air temperature, humidity, precipitation, wind speed, wet-bulb temperature, collected hourly from African cities.
  - Energy Data: Annual energy consumption data from various sources including renewables, fossil fuels, and nuclear power, measured in TWh.
  - Water Usage Efficiency: Direct and indirect water consumption data measured in liters per kilowatt-hour (L/KWh) for both cooling (onsite) and energy production (offsite).

### Secondary Sources (for Context):

- GeoJSON: African country boundaries (e.g., from geopostcodes or Natural Earth) to generate the choropleth map.
- LLM Inference Metrics: Data on token generation speed and energy cost from the accompanying research by Li et al..

### Data Fusion Strategy
- We will merge the Shumba et al. CSV data with the GeoJSON utilizing the ISO-3 country codes as the primary key.

### Backup Plan
- If the granular hourly data proves too heavy for client-side rendering (D3.js), we will pre-aggregate the data into monthly averages using Python (Pandas) to ensure smooth performance in the browser.

---

## 4. Related Work

| Project / Reference | Interest for our Project | Potential Improvement (Our Gap)|
|------------|-------------|----------------------------------|
| **“Water and Energy Nexus Dashboard” (World Bank Open Data, 2022)** | Interactive dashboard exploring water and energy usage worldwide. | Provides inspiration for layout and color schemes; could be improved by adding deeper interactivity and African-specific focus. |
| **“Africa Energy Outlook Visualization” (IEA, 2023)** | Visual report on African energy mix and projections. | Great example of storytelling; lacks integration of environmental or water-related indicators. |
| **“Global Water Usage Visualization” (Kaggle Project)** | Community visualization of water use statistics. | Offers technical inspiration for D3.js components; limited dataset and outdated data. |

These projects guide our visualization strategy but leave space for improvement, especially in **interactivity**, **data granularity**, and **contextual correlation between climate, energy, and water efficiency**.

---

## 5. Organization and Workflow

### Communication & Tools:

- Code & Tracking: GitHub (Issues for tasks, Wiki for documentation, Projects board for Kanban).   

- Jira (Atlassian) for project planning and tracking of the main deadlines.

- Weekly Comms: Discord channel for quick synchronization.

- Version Control: Strict "Feature Branch" workflow. No direct commits to main. Pull Requests (PR) required for all merges.

### Work Sessions (Milestones):

- Nov 12 - Nov 26: Data cleaning (Python) and Skeleton Setup (HTML/D3).

- Nov 27 - Dec 17: Core Development (Map View & Charts).

- Dec 18 - Dec 31: Interaction Implementation (Linking & Brushing).

- Jan 06 - Jan 15: Polish, Storytelling (Scrollytelling), and Peer Review adjustments.

### Roles:

- Data Lead : Pre-processing Python scripts, CSV cleaning, JSON generation.

- Vis Architect : D3.js core logic, scale definitions, map projection.

- Interaction Designer : UI controls, event listeners, cross-view interactions.

- Project Manager/Doc : Wiki maintenance, progress tracking, work synchronization, final report.

---

## 6. Initial Design Sketches

Our current ideas were refined through *Crazy 8’s* and brainstorming sessions.  
Below is a summary of the final three visualization concepts selected:

1. **Interactive Geographic Map:**  
   - Shows African countries colored by temperature or climate type.  
   - Overlays indicators such as WUE, energy type, or consumption.  
   - Tooltips provide contextual data (country name, values, year).

2. **Stacked Area Chart (Time Series):**  
   - Displays the evolution of energy source consumption (renewable vs. non-renewable) over time.  
   - Users can filter by country or region.

3. **Heatmap / Calendar View:**  
   - Visualizes seasonal or monthly patterns in energy and water consumption.  
   - Highlights peaks in inefficiency or water usage.  

<p align="center">
  <img src="https://github.com/user-attachments/assets/b250fcfd-4c30-4e3f-a317-a61d0dcbb31f" width="45%" />
  <img src="https://github.com/user-attachments/assets/95410c0a-7218-4ce9-9fc3-254dea4fd9e8" width="45%" />
</p>


---

## 7. Next Steps

- **Data Cleaning & Preprocessing:** Address missing values, unify country codes, and prepare for D3.  
- **Prototype Implementation:** Start building the map component and connect it to real data.  
- **Iteration:** Collect feedback and refine interaction design and readability.  
- **Documentation:** Continuously update this Wiki with progress reports and lessons learned.

---

## 8. References

- HuggingFace – *Water Efficiency Dataset for African Countries*  
- World Bank Open Data – *Water and Energy Indicators*  
- IEA (2023) – *Africa Energy Outlook*  
- Kaggle – *Global Water Use Dataset*  

---

*This scoping document will serve as the foundation for our GitHub Wiki project page and guide our technical and design decisions moving forward.*
