# EVGA Team - Project Scoping Document

**Team Members:** Anh Duy • Guilhem Dupuy • Edgar Demeude • Vincent ABCD  
**Program:** M2 Data Visualization – Lyon 1 University  
**Date:** November 12, 2025  

---

## 1. Problem Statement – What Problem Are We Addressing?

As future researchers in Artificial Intelligence, we are deeply concerned about the **environmental impact of AI systems**, which is often discussed but remains difficult to **measure and visualize precisely**. Energy consumption and water usage in data centers — key infrastructures powering AI — are major contributors to this impact.  

Our project builds upon *A Water Efficiency Dataset for African Data Centers* and the research work of its original authors. Through this project, we aim to **analyze and visualize water efficiency data across African data centers and countries**, exploring how climate conditions, energy consumption, and water usage interact.

The ultimate goal is to **make these relationships tangible and understandable** through interactive visualizations that reveal patterns, regional disparities, and express in an easily understandable way the impact of various LLMs (GPT4, Lama) on water and energy consumption.

---

## 2. Target Audience and Key Tasks

### Target Audience
Our visualization is designed for:
- **Researchers and students in Artificial Intelligence and sustainability**, who want to better understand and quantify the environmental footprint of AI infrastructures.  

- **Policymakers, NGOs, and institutions** involved in digital sustainability and resource management across Africa.  


### Key Tasks
Users will be able to:
1. **Compare** energy comsumption in African data centers accross different energy soucres and countries over time.
2. **Explore** the **relationship between AI-related infrastructures, climate conditions, and water consumption**.
3. **Identify** which **energy sources and regional contexts** contribute most to efficient or inefficient water use in data centers.  

These tasks were chosen because they highlight the **environmental trade-offs at the intersection of AI, energy, and water**, offering valuable insights for both scientific research and sustainable policy design.


---

## 3. Data Sources

### Main Dataset
- **Name:** Water Efficiency Dataset for African Countries  
- **Source:** [HuggingFace](https://huggingface.co/datasets/masterlion/WaterEfficientDatasetForAfricanCountries/blob/main/water_efficiency_dataset_card.md)  
- **Content:**  
  - Weather Data: Air temperature, humidity, precipitation, wind speed, wet-bulb temperature, collected hourly from African cities.
  - Energy Data: Annual energy consumption data from various sources including renewables, fossil fuels, and nuclear power, measured in TWh.
  - Water Usage Efficiency: Direct and indirect water consumption data measured in liters per kilowatt-hour (L/KWh) for both cooling (onsite) and energy production (offsite).
- **Strengths:** Comprehensive dataset with environmental and energy indicators.  
- **Limitations:** Differences in measurement frequency and granularity between cities, no latidude & longitude coordinates for visual representation

### Additional Data (Planned or Optional)
- **Geographical Coordinates:** For map visualization (to be merged manually or via a standard ISO country list).  
- *Optional* **Population and GDP data:** To contextualize efficiency metrics (from World Bank Open Data).

### Backup Plan
If we face major data quality or coverage issues, we will:
- Focus on a smaller subset of cities with the most complete data.

---

## 4. Related Work

| Reference | Description | Relevance / Possible Improvement |
|------------|-------------|----------------------------------|
| **“Water and Energy Nexus Dashboard” (World Bank Open Data, 2022)** | Interactive dashboard exploring water and energy usage worldwide. | Provides inspiration for layout and color schemes; could be improved by adding deeper interactivity and African-specific focus. |
| **“Africa Energy Outlook Visualization” (IEA, 2023)** | Visual report on African energy mix and projections. | Great example of storytelling; lacks integration of environmental or water-related indicators. |
| **“Global Water Usage Visualization” (Kaggle Project)** | Community visualization of water use statistics. | Offers technical inspiration for D3.js components; limited dataset and outdated data. |

These projects guide our visualization strategy but leave space for improvement, especially in **interactivity**, **data granularity**, and **contextual correlation between climate, energy, and water efficiency**.

---

## 5. Organization and Workflow

### Communication Tools
- **GitHub Repository & Wiki:** Pull & Branch tracking, versioning, and milestone tracking 
- **Discord:** Daily communication and quick coordination.  
- **Email:** For official documentation and file sharing.
- **Jira (by Atlassian)** For task distribution & follow up, and progress tracking.

### Work Sessions (Planned)
- **Weekly group meetings:** 30-min sessions to review progress and align on tasks.
- **Reccurent work sessions**, split between remote autonomous sessions and group sessions.
- **Peer review sessions:** Each milestone will be tested by another group for feedback.

### Roles
| Member | Shared Responsibilities |
|---------|-------------|--------------------------|
| **Anh Duy** | All contribute to visualization design and debugging |
| **Guilhem Dupuy** | All contribute to visualization design and debugging |
| **Edgar Demeude** | All contribute to visualization design and debugging |
| **Vincent ABCD** | All contribute to visualization design and debugging |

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

> These sketches are available in our GitHub Wiki under `/sketches/final/`.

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
