## Title
**Planning and Managing Groundwater Source in the Jordan River Basin based on Reliability Analysis**  
* **Date**: May 5, 2016 
* **To**: Steven J. Burian
* **From**: Hessam Tavakol-Davani, Yonas Tesfu, Seungyub Lee
* **Subject**: Final Report

***

## Table of contents
* [Abstract](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/wiki/Final-Report#abstract) 
* [Introduction](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/wiki/Final-Report#introduction)    
* [Problem Description](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/wiki/Final-Report#problem-description)    
* [Background](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/wiki/Final-Report#background)    
    * [Stakeholder](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/wiki/Final-Report#stakeholder)    
    * [Water Sources](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/wiki/Final-Report#water-sources)    
    * [Current WEAP model](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/wiki/Final-Report#current-weap-model)       
* [Forecast future conditions](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/wiki/Final-Report#forecast-future-conditions)    
* [Performance Metrics](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/wiki/Final-Report#performance-metrics)    
* [Develop Alternatives](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/wiki/Final-Report#develop-alternatives)    
* [Evaluate Alternatives](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/wiki/Final-Report#evaluate-alternatives)    
* [Select a Best Alternative](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/wiki/Final-Report#select-a-best-alternative)    
* [Conclusion](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/wiki/Final-Report#conclusion)    
* [References](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/wiki/Final-Report#references)    

  


***
## Abstract
  This project is looking for best time of Salt Lake City Department of Public Utilities’ (SLCDPU) additional groundwater well installation based on reliability. For this purpose, new water evaluation and planning (WEAP) model has been proposed. SLCDPU had water evaluation and planning (WEAP) model for water resource management purpose, but the groundwater well is not in consideration. New WEAP model includes groundwater well and installation time is simulated using scripting option. By this scripting, the model can simulate up to 60 scenarios automatically. Candidate installation time is from 2016 to 2030 and total simulation period is 1981 to 2050. Assume 2015 as current status, WEAP model use historical precipitation data for 1981 to 2014 and projected precipitation data from 2015 to 2050. Projected precipitation is created by coupled model intercomparison project (CMIP) model using climate change factor. This process also done automatically by scripting option in WEAP. Demand projection is also in consideration by two option: one, population growth rate, one, water conservation strategies. With all information, WEAP model concludes 2025 is best time for additional well installation.

## Introduction
  This project is part of class project for Water Resources Engineering, University of Utah. Each group will choose a stakeholder in the Jordan River basin, identify the objective, and propose metrics to quantify achievement towards that objective. Water Evaluation and Planning (WEAP) model is used to evaluate the proposed solution against the metric(s) defined for the stakeholder.  Our project select Salt Lake City Department of Public Utilities (SLCDPU) as stakeholder and find best time for additional well installation. Following paragraphs summarize semester long class project following rational planning steps.

## Problem Description
  Utah has been one of the top five fastest growing states since 2008, with a population expected to continue growing well into the future [1]. This population growth is also increasing the water demand in Utah, while available water is constant or decreasing. SLCDPU is looking for additional water source to meet the growing demand or reduce demand by water conservation strategies [2]. Water conservation planning and implementation are critical strategies employed by Public Utilities to sustain their water supply in light of an ever increasing population, increasing demand, and changes in short and long-term supply levels due to weather fluctuations and climate change [3].    
  Climate change and population growth is a huge concern in Utah and SLCDPU as well. Most of water in Salt Lake County is supplied from snow pack. Climate change shift precipitation trend to rain from snow. Also increase the average or minimum temperature which leads rapid and earlier melt of snow pack. While climate change decreases water availability, population growth increases the water demand. So there are needs of the increasing water supply as well as decreasing demand. Water conservation is the major solution that SLCDPU is looking for, however, there are some possible water resources to meet the growing demand, and groundwater is one of those water source. Using groundwater will affect future generation’s water availability. Determining the best time to install new wells along with water conservation is difficult without the simulating model. 

## Background
### Stakeholder
Salt Lake City Department of Public Utilities is committed to serving our customers and protecting our environment by delivering high-quality drinking water, managing flood control and storm water, collecting and treating wastewater to standards that exceed EPA regulations, and maintaining and enhancing public street lighting. They actively protect their source waters and promote its efficient use. Established in 1876, the Utility is the oldest retail water provider in the West. Their mission is listed as following:    

1. Delivering high quality of drinking water    
2. Managing flood control and storm water    
3. Collecting and treating wastewater to standards that exceed EPA regulations    
4. Maintaining and enhancing public street lighting    

The Utility provides culinary water to over 345,000 residential customers, and serves nearly 92,000 connections within Salt Lake City, Cottonwood Heights, Holladay, Millcreek Township, and portions of Murray, Midvale, and south Salt Lake, a service area of 195 square miles (Figure 1). Included in our customer base are an international airport, two universities, numerous hospitals, public schools, and over 1400 acres of irrigated public parks and golf courses.    

![Schematic of Service Area of SLCDPU](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/blob/master/Images/Schematic of Service Area of SLCDPU.png)    
Fig 1. Schematic of Service Area of SLCDPU

Following six options are recommendations for water resources from SLCDPU [2].
* Additional Water Supply –Salt Lake City will need additional dry year water supply to meet projected demands. It is recommended that the Utility continue to pursue opportunities to develop new water. This will likely need to include the development of additional ground water and surface water supplies, ULS water, and wastewater reuse.
* Source Reliability – The development of additional supply as described above will be adequate to meet long term needs only if all sources are available and operating at capacity. To account for the potential loss of a source, it is recommended that the Utility consider securing additional sources or work to improve the reliability of its existing sources. Related to this, but not addressed in the conclusions of the Major Conveyance Study, is the need to continue source protection, especially in critical watershed areas.
* System Production Capacity – It is estimated that the ultimate peak day demand in the City will be approximately 40 mgd greater than its current production capacity. If 5 mgd of additional capacity is developed through new surface water sources, it is recommended that an additional 35 mgd be developed through new ground water or other sources.
* Timing of Supply Development – It is recommended that the Utility continue to monitor annual demands to optimize the timing of new source development. Variations in development patterns in the northwest quadrant of the City or other areas could delay the need for additional supply.
* Conservation – All of the conclusions contained in this report are based on Salt Lake City successfully reaching its long-term conservation goal of a 25 percent reduction in per capita water use by the year 2050 using the year 2000 as the baseline. It is recommended that Salt Lake City continue to actively promote conservation to achieve this goal.
* Global Climate Change – The Utility currently uses a number of surface water sources whose yields are highly dependent on snow pack. If changes in global climate result in reduced snow pack, yields from sources could be significantly diminished. The results of this report are based on historic water yields. If global climate change or other factors permanently lower the yield of existing sources, the Utility will need to develop additional storage or other water resources to meet the shortfall.


### Water Sources
55% of water used in SLCDPU service area comes from river system. Table 1 shows the capacity of each existing water source within the service area. Major river sources are little cottonwood, Big Cottonwood, Parlyes Creek, and City creek. Also two big reservoir Little Dell and Mountain Dell are used as water source. Last major water source is groundwater.

Table 1. Existing Source Capacities for Public Utilities Service Area    
![Existing Source Capacities for Public Utilities Service Area](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/blob/master/Images/Existing Source Capacities for SLCDPU.png)    

* Surface Water Sources – Public Utilities holds water rights in several stream systems emanating from the Wasatch Mountains, and treats this surface water at its own treatment plants in Big Cottonwood, Parleys, and City Creek Canyons. It also treats water it holds rights to in Little Cottonwood Creek at a treatment plant owned by Metropolitan Water District of Salt Lake & Sandy (MWDSLS) in which Public Utilities is a member agency.
* Ground Water Sources – SLC holds water rights for a number of ground water sources. Some of these sources are artesian wells and springs that require little or no pumping and are used year round. The other ground water sources are pumped wells that are generally used only during the summer months to meet peak demands.
* Preferred Rights in MWDSLS – This category of supply consists of water received by Public Utilities through its membership in MWDSLS. Prior to 2005, this only included water stored in Deer Creek Reservoir. Since 2005, additional water has been added incrementally from storage in Jordanelle Reservoir.	


### Current WEAP model
WEAP is a user-friendly software tool that takes an integrated approach to water resources planning. Operating on the basic principle of water balance accounting, WEAP is applicable to municipal and agricultural systems, single subbasins or complex river systems. Moreover, WEAP can address a wide range of issues, e.g., sectoral demand analyses, water conservation, water rights and allocation priorities, groundwater and streamflow simulations, reservoir operations, hydropower generation and energy demands, pollution tracking, ecosystem requirements, and project benefit-cost analyses.    
Currently SLCDPU has the WEAP model which can simulate the future demand based on river and reservoir as source for the service area.  Existing WEAP model is shown in Fig 2.

![Schematic of existing WEAP model](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/blob/master/Images/Schematic of existing WEAP model.png)    
Fig 2. Schematic of existing WEAP model

Although river and reservoir includes most of water source in the service area, groundwater source still takes a considerable portion of the whole water source. So work here will modify existing WEAP model by adding groundwater source and evaluate more realistic results from modified model. In addition, as SLCDPU considers new wells for future water source and also looking for best timing, capacity as well as best timing for each groundwater source will be simulated using developed model. The best timing will be seek by using reliability of the system.    
Current model uses rainfall-runoff and precipitation data are achieved based on climate change factor. All the aforementioned issues are related to supply part. For the better estimation on demand part, additional analysis on demand projection will be considered by various data.    

## Forecast future conditions
 Currently SLCDPU has the WEAP model which can simulate the future demand based on river and reservoir as source for the service area.  Existing WEAP model is shown in figure 3.

![Schematic of future demand and water availability trend](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/blob/master/Images/Schematic of future demand and water availability trend.png)    
Fig. 3 Schematic of future demand and water availability trend.    

There are two important changes that feasibly or already effecting future condition. Those two are climate change and population growth as already mentioned earlier. Fig. 3 illustrates potential impacts to water supply with shifting supply and demand caused by climate change. The solid blue and red lines represent the 30 year mean of Public Utilities’ water resources emanating from the four Wasatch streams, and total water demand, respectively. The dashed blue line shows the change in water supply from the Wasatch streams if temperatures increase 5° F, and the dashed red line is a hypothetical future demand scenario. Under current conditions, storage and groundwater are needed to make up the volume difference between late summer (~July–October) supply and demand (the solid lines). Under possible future conditions, additional storage and groundwater may be needed to make up for the larger late-summer volume difference between future supply and demand (the dashed lines). In this project, in order to simulate the climate change, future precipitation have been projected. This projected precipitation is achieved by http://gdo-dcp.ucllnl.org website. Detail process can be found [here](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/blob/master/WEAP-model/Projected%20Precipitation.docx). Also the increase in demand is projected based on the population growth rate. Population growth rate for Salt Lake City, Midvale, and Murray is 1.5%, 7.01%, and 0.79% respectively.

## Performance Metrics
Performance metrics considered here is reliability. This will show how the system works for the decreased or increased water supply and population (or demand). Reliability analysis is done by WEAP model. WEAP model itself can calculate reliability following equation (1)    

![Equation 1](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/blob/master/Images/Equation 1.PNG)    

Reliability in WEAP is the percent of the timesteps in which a (demand site’s demand/flow requirement’s demand/reservoir’s hydropower energy demand) was fully satisfied. For example, if a demand site has unmet demands in 6 months out of a 10-year scenario, the reliability would be (10x12-6)/(10x12)=95% [4]


## List of Alternatives
SLCDPU plans to develop new source to meet the growing future demands. New source is divided into four categories, (1) new wells, (2) additional surface water, (3) wastewater reuse, and (4) Utah Lake System water. Detail information is given by [3]    
* New Wells – Public Utilities has planned for the development of additional wells at various locations throughout its system. The City estimates development of current City rights could yield up to 12,000 acre-ft additional ground water.    
* Additional Surface Water Development – A potential new surface water supply from Millcreek Canyon or from other surface water sources. Estimated production from new surface water sources is 3,300 acre-ft during dry years and 3,967 acre-ft during average water years.    
* Wastewater Reuse – Public Utilities is actively pursuing opportunities for wastewater reuse. Probable reuse opportunities currently being studied include irrigation of two large golf courses and a park area near the wastewater treatment plant.    
* Utah Lake System Water – Public Utilities has petitioned Central Utah Water Conservancy District (CUWCD) through MWDSLS for Central Utah Project (CUP) water in the planned Utah Lake System (ULS). The total volume of water MWDSLS has petitioned for is 8,600 acre-ft, to be divided between Public Utilities and Sandy City. For this analysis, it has been estimated that Public Utilities’ portion of this water will be 4,750 acre-ft.    
Table 2 summarizes the plans for each water sources. 

Table 2. Projected Dry Year Production for Public Utilities Service Area Existing and Future Sources    
![Projected Dry Year Production for Public Utilities Service Area Existing and Future Sources](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/blob/master/Images/Projected Dry Year Production for Public Utilities Service Area Existing and Future Sources.png)    

Other alternative is water conservation. SLCDPU’s current water conservation program goal reflects the state-wide goal of reducing consumption 25 percent by the year 2025 from the baseline year of 2000, as measured by gallons per capita daily consumption (gcpd) [2].    

## Develop Alternatives
Among the all alternatives, we only consider new well and water conservation strategies. But, more detail alternatives will be considered in new well construction as best time. Therefore, the candidate time of installation is ranging between 2016 and 2030, and each of these scenario acts as alternatives. Water conservation is also considered as alternative along with new well installation. For simplification and lack of data, we assumed constant value for this alternative. We actually contact Laura Briefer and ask for data, but never get respond from her. With this background, we have to make few assumptions at least to create basic model for further usage. Although we included numbers of assumption to the model, this model is can be easily modified by other user just by changing some values in model. Assumption we made to create model is summarized as following    
1. Capacity of existing well and new well is following the value summarized in Table 2.    
2. All the groundwater system is considered as only one well in WEAP.    
3. By assuming discount rate is constant during the planning period, new well construction cost is neglected since all installation time will have same cost.    
4. Operation cost is included, but not considered when determining best time for installation.    
5. Water conservation will be constantly affect during the planning period.    

Developing alternative requires modification of existing WEAP model. Water conservation can be easily considered by changing DSM Savings value for all demand sites as shown in Fig. 4.    

![Water conservation in WEAP](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/blob/master/Images/Water conservation in WEAP.png)    
Fig. 4 Water conservation in WEAP.    

Value we used in WEAP is 0.51% for all demand site. This value is derived from [2], but more simple analysis has been done by assumption.    
New well installation is considered by using step function. Converting the unit in Table 2. The value is entered to the WEAP. As we assumed, to make sure enough water can withdrawal from the well, storage capacity and initial storage is using same value from Table 2, and the maximum withdrawal and natural recharge is also the same number but bi-monthly value (divide storage capacity into 6 month). Examples are shown in Fig. 5.    

![New well in WEAP](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/blob/master/Images/New well in WEAP.png)    
Fig. 5 New well in WEAP.    

The values for the new wells in WEAP is automatically changed by scripting option. Values are entered in terms of step function. Examples of scripting is shown in Fig. 6, and the whole scripting can be found in [here](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/blob/master/WEAP-model/Scripting_3).    

![Scripting for new well installation](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/blob/master/Images/Scripting for new well installation.png)    
Fig. 6 Scripting for new well installation.     

This scripting includes calculation of operation cost. Averaged cost for operation and maintenance is estimated to be $0.0000001 per cubic meter by [5]. There are two additional scripting code for projected precipitation creation ([Here](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/blob/master/WEAP-model/Scripting_1)) and adaption to WEAP ([Here](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/blob/master/WEAP-model/Scripting_2)). Each scripting can be found by link after each scripting. Demand projection owing to the population growth is considered as shown in Fig. 7.    

![Population growth in WEAP](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/blob/master/Images/Population growth in WEAP.png)    
Fig. 7 Population growth in WEAP.    

Finally, schematic of proposed WEAP model is shown in Fig 8, and model is available [here](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/blob/master/WEAP-model/Salt%20Lake%20City_WRP.zip).

![Schematic of proposed WEAP model](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/blob/master/Images/Schematic of proposed WEAP model.png)    
Fig. 8 Schematic of proposed WEAP model. 

## Evaluate Alternatives 
Evaluation of alternatives can be easily done by clicking Run Script button in scripting option. By running script, the csv format file will be automatically created to store all results. Name of result file will include initial running time so that to save multiple result without changing name of existing file. The model will run for 15 different installation time with four different scenario for each installation time. Summary of results are shown in Fig 9 and details can be found [here](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/tree/master/Results).    

![WEAP model results](https://github.com/hessamTD/SLC-Department-of-Public-Utilities/blob/master/Images/WEAP model results.png)    
Fig. 8 WEAP model results.  
 
## Select a Best Alternative
As shown in Fig. 9, the reliability will decrease as installation time put offs. However, early install will increase the operation cost as well. Red box in each demand site is indicating the period when reliability is almost constant. This constant means reliability is same for 2 decimal point. Considering operation cost, with in the boxed period, later installation will lower the operation cost. Agriculture and Midvale has 2024 as latest time within the box, and 2026 for Salt Lake City and Murray. In conclusion, best time of new well installation is determined as average of all demand site which is 2025.

## Conclusion
In this project, we developed the new WEAP model for SLCDPU. New WEAP model enables to simulate the future water resource management including groundwater source. Furthermore, the model can be used as tool for determining installation time of new well. Even though the model includes numbers of assumption, this model is meaningful for following reasons:    

1) New model can consider most of water sources used for SLCDPU    
2) Scripting model enables automatic multi-period scenario simulation.    
3) Adaptability of model is high enough to replace with more accurate data if it can be achieved later.    

The best alternative with proposed model seems to be new well installation in 2025. This may vary based on the stakeholder’s preference, but the sets of results are expected to give an idea of when to install new well. 

## References
[1] Utah Foundation, “A Snapshot of 2050: An analysis of Projected Population Change in Utah”, Report Number 720, April 2014    
[2] Salt Lake City Department of Public Utilities, “2009 Water Conservation Master Plan”, 2009, PDF    
[3] Salt Lake City Department of Public Utilities, “2014 Salt Lake City Water Conservation Master Plan”, 2014, http://www.slcdocs.com/utilities/PDF%20Files/2014%20SLC%20Water%20Conservation%20Master%20Plan.pdf    
[4] Stockholm Environment Institute, “WEAP User Guide”    
[5] Rizzo, D. M., & Dougherty, D. E. (1996). Design optimization for multiple management period groundwater remediation. Water Resources Research, 32(8), 2549-2561.