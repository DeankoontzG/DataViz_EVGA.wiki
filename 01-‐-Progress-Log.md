# Progress Log - EVGA Team

Welcome to the Progress Log for the EVGA Team's project. This page will serve as a comprehensive log of the project's development, tracking our progress and documenting the key milestones throughout the project lifecycle. Each step will be detailed and organized by phase, from data choice to final presentation.

Project Phases

The project will be divided into the following phases, each with its own dedicated section. This log will include details about the tasks we have completed, challenges we have faced, and the key insights we've discovered.

### [**Step 1 - Dataset Selection and Initial Questions**](https://github.com/DeankoontzG/DataViz_EVGA/wiki/02-%E2%80%90-Step-1-%E2%80%90-Dataset-Selection-and-Initial-Questions)  
*EVGA Team*  
**Date**: 12/11/2025  
**Status**: Completed 

### [**Step 2 - Project Scoping Document**](https://github.com/DeankoontzG/DataViz_EVGA/wiki/03-%E2%80%90-Step-2-%E2%80%90-Project-Scoping)
*EVGA Team*  
**Date**: 19/11/2025
 **Status**: Completed

### [**Step 3 - Peer Review**](https://github.com/DeankoontzG/DataViz_EVGA/wiki/04-%E2%80%90-Step-3-%E2%80%90-Peer-Review)
**Date**: 08/12/2025
**Status**: Completed

### **Step 4 - Data Cleaning and preparation**
**Date** : December 2025
**Status**: Completed
Preparatory step of the project : from our data source, we needed to extract and aggregate the pieces of information relevant to the project.
It was done in [2_data_exploration_improved_V2.ipynb](https://github.com/DeankoontzG/DataViz_EVGA/blob/main/notebooks/2_data_exploration_improved_V2.ipynb) file. 
Among the main problems that required correction : 
- **Units** : some units provided by the authors of the dataset were inconsistent. For instance, energy information, supposedly given in TWh, was 1000s of times exceding the worldwide energy consumption. This double check allowed us to understand that the data was most likely given in kWh.
- **Aggregation Method**: The dataset did not specify the granularity of the records (whether data points referred to a city, a country, or a specific date). We performed an in-depth data exploration to identify these levels of detail, which was essential for accurate aggregation.

### **Step 5 - Project design : choice of the format, what we wanted to say through the project, and decomposition into views**
**Date**: 8 to 21/12/2025
**Status** : Completed
**What we wanted to show** : Based on the available data, we came to the conclusion that we aimed at giving an understanding of : 
- Energy consumption of Data Centers, and its distribution amongst countries
- Associated water impact
- Climate, and its correlation with energy and water consumption
**How** : Rather than simply presenting a series of disconnected visualizations, we chose a storytelling approach. This allows us to link the visualizations together into a coherent and easy-to-understand narrative.
**Breakdown into views** : In order to make it easier to split work between teammembers, we established a list of views we wanted to display : 
- Choropleth Map: To explore various climate conditions (temperature, wind, etc.), featuring a side-panel line graph that updates specifically for the selected country.
- Animated Choropleth Map: Representing the seasonal patterns of water consumption and its correlation with climate.
- 100% Stacked Bar Chart: Displaying the energy mix across different countries.
- Stacked Bar Charts: Two separate diagrams showing the overall energy and water consumption per country.
- Animated Choropleth Map (Projection): To visualize projected trends in water consumption based on rising temperatures (global warming scenarios).
- Waterfall Chart: Illustrating the potential savings achievable by each country through improvements in water usage efficiency.

Examples of sketches : 
<p align="center">
  <img src="https://github.com/user-attachments/assets/421ff510-300a-46fe-aaca-b5c50892f5d9" width="45%" />
  <img src="https://github.com/user-attachments/assets/d63bcb3c-5a4e-4f7b-ad5b-0c2d945233b6" width="45%" />
</p>

### **Step 6 - Views coding and storytelling writing**
**Date** : 21/12/2025 to 14/01/2026
**Status**: Done
- Created D3.js v7 base structure (HTML, JS, CSS).
- Implemented preliminary choropleth map and added tooltip showing detailed energy mix per country.
- Added interactivity: country selection updates WUE and climate charts dynamically.
- Designed legends, color scales, and responsive layout.

### **Step 7 - Iterative peer reviews and improvements**
**Date** : 21/12/2025 to 14/01/2026
**Status**: Done
All views were reviewed by at least 1 team member who didn't implement them. We tried as much as possible to work in an iterative way, inspired from Sprints of the Agile methodology.

### **Step 8 - Code cleaning and last improvements**
**Date** : 14/01/2026 to 21/01/2026
**Status**: Done
- Implementation of the nice-to-have functionalities
- Finalization of the Wiki (ProgressLog)
- Cleaning of the repository: removed .DS_Store, .ipynb_checkpoints, and unused assets.
