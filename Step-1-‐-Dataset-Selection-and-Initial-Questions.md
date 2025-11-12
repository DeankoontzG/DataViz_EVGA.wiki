# **Step 1 - Dataset Selection and Initial Questions**  
*EVGA Team - Project Overview*  
**Date**: 12/11/2025  
**Status**: Completed  

---

## **1. Dataset Selection**

For the project, we selected a dataset related to water efficiency across African countries. The dataset can be accessed from [HuggingFace](https://huggingface.co/datasets/masterlion/WaterEfficientDatasetForAfricanCountries/blob/main/water_efficiency_dataset_card.md). 

The dataset provides information about :
* Weather Data: Air temperature, humidity, precipitation, wind speed, wet-bulb temperature, collected hourly from African cities.
* Energy Data: Annual energy consumption data from various sources including renewables, fossil fuels, and nuclear power, measured in TWh.
* Water Usage Efficiency: Direct and indirect water consumption data measured in liters per kilowatt-hour (L/KWh) for both cooling (onsite) and energy production (offsite).

---

## **2. Context - Formulating "How Might We" Questions**

In the initial phase of our project, we asked ourselves a series of "How might we" questions to guide the direction of our analysis and identify the most interesting insights we could extract from the dataset. Here are some examples of the questions we considered:

- How might we understand which regions are most affected by Data Centers and their water consumption patterns?
- How might we compare the average water and energy consumption per country across Africa?
- How might we break down energy consumption by renewable, non-renewable, and nuclear sources?
- How might we analyze the impact of climate (e.g., temperature, rainfall) on water usage efficiency (WUE)?
- How might we visualize the impact of heat on water consumption efficiency?
- How might we analyze the percentage of water lost due to leaks in different regions?
- How might we identify seasonal patterns in the time series data for water usage and energy consumption?
- How might we explore the geographical correlations between energy and water consumption in African countries?
- How might we examine the relationship between climate zones and energy or water consumption?
- How might we analyze the factors that drive inefficiency in water use in regions with low WUE?

**Voting:**  
After brainstorming, each team member was given three votes to prioritize the most interesting questions. The questions with the most votes were selected for further exploration.

---

## **3. Brainstorming and Idea Development**

We then selected one of the highest-voted questions for deeper exploration:  
**"How might we explore geographical correlations between water consumption, energy consumption, WUE (Water Usage Efficiency), and energy types used?"**

In the brainstorming session (15 minutes), each team member sketched ideas for visualizations that could help answer this question. We came up with the following ideas:

- **Geographic map of Africa**: Using colors to represent temperature/climate for each country/region, overlayed with energy consumption data (differentiated by renewable, non-renewable energy) and WUE efficiency.
- **Time Series Graph (Stacked Area Chart)**: This visualization would show the evolution of energy consumption types (oil, wind, hydroelectric, nuclear) over time for each country, potentially with a slider to compare countries.
- **Heatmap or Calendar View**: Displaying seasonal variations in water consumption or energy consumption over time for each country, visualized on a calendar or heatmap.

---

## **4. Data Sketching and Evaluation**

During this phase, we evaluated the dataset to identify the available variables, data points, and potential gaps. Here are the key steps we followed:

- **Available Data**: We confirmed that the dataset includes energy consumption, water consumption, and WUE for each country, as well as metadata such as country names, regions, and energy sources used.
- **Desired Data**: We identified that adding geographic coordinates (latitude/longitude) could help us create a geographic map for visualization. This would enable us to display geographic regions more effectively. We will also need to dive deeper into our understanding of D3, to find an efficient way to program such a map.

---

## **5. Ideation - Crazy 8's**

Using the Crazy 8's technique, we spent 8 minutes sketching 8 different variations of the three most promising visualization ideas. Here are some outcomes from this phase:

1. **Geographical Map**: An interactive map with colored regions based on temperature or climate, with tooltips displaying energy and water usage statistics.
2. **Stacked Area Chart**: A graph showing the evolution of each energy type over time, with the option to filter by country or region.
3. **Heatmap/Calendar View**: A visual calendar showing the seasonal variation in energy and water consumption across the year for each country.

---

## **6. Refinement and Final Ideas**

After reviewing the ideas, we selected the three most promising visualizations and refined them. We considered the available data and ensured that each concept could be implemented with the existing dataset. 

The three final ideas were:

1. **Interactive Geographic Map**: Displaying temperature, energy consumption, and WUE using color gradients. We will try to allow the user to customize as much as possible the vizualisation by the use of sliders & checkboxes, while keeping an esaily understandable UI.
2. **Stacked Area Chart (Time Series)**: Showing the evolution of different energy sources over time.
3. **Heatmap/Calendar View**: Representing seasonal variations and energy consumption in a clear, calendar-style format.

We will continue to refine these ideas and build the necessary visualizations in the upcoming phases of the project.

---

## **Next Steps**

- **Data Exploration**: Further deep dive into the dataset to clean and preprocess the data.
- **Visualization Design**: Start implementing the geographic map, stacked area chart, and heatmap.
- **Refinement**: Evaluate and improve visualizations based on feedback.

---

## **Conclusion**

This step of the project focused on understanding the dataset, formulating key questions, brainstorming visualization ideas, and refining our approach. We are now ready to begin the next phase of the project: exploring and designing the visualizations based on the refined ideas.

---

**Notes**:  
- This page is a summary of our initial process in the project. We will update it as we move to the next steps and continue developing our visualizations.