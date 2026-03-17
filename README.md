GITHUB README!

<h1 align="center">Hi 👋, I'm Rishav Singh</h1>
<h3 align="center">A passionate data analyst trainee from India</h3>

<p align="left"> <img src="https://komarev.com/ghpvc/?username=rishav0542&label=Profile%20views&color=0e75b6&style=flat" alt="rishav0542" /> </p>

- 🔭 I’m currently working on **Data Analytics Projects**

- 🌱 I’m currently learning **Data Science and it's core domain**

- 💬 Ask me about **Data and insights!**

- 📫 How to reach me **singh.rishav086@gmail.com**

<h3 align="left">Connect with me:</h3>
<p align="left">
<a href="https://linkedin.com/in/https://www.linkedin.com/in/rishav-singh-11720b298/" target="blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/linked-in-alt.svg" alt="https://www.linkedin.com/in/rishav-singh-11720b298/" height="30" width="40" /></a>
<a href="https://www.topcoder.com/members/221005" target="blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/topcoder.svg" alt="221005" height="30" width="40" /></a>
</p>

<h3 align="left">Languages and Tools:</h3>
<p align="left"> <a href="https://www.mysql.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mysql/mysql-original-wordmark.svg" alt="mysql" width="40" height="40"/> </a> <a href="https://pandas.pydata.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/2ae2a900d2f041da66e950e4d48052658d850630/icons/pandas/pandas-original.svg" alt="pandas" width="40" height="40"/> </a> <a href="https://www.python.org" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="python" width="40" height="40"/> </a> <a href="https://scikit-learn.org/" target="_blank" rel="noreferrer"> <img src="https://upload.wikimedia.org/wikipedia/commons/0/05/Scikit_learn_logo_small.svg" alt="scikit_learn" width="40" height="40"/> </a> <a href="https://seaborn.pydata.org/" target="_blank" rel="noreferrer"> <img src="https://seaborn.pydata.org/_images/logo-mark-lightbg.svg" alt="seaborn" width="40" height="40"/> </a> </p>


# UPS Logistics Optimization

![UPS Logo](https://via.placeholder.com/800x200?text=UPS+Logistics+Optimization) <!-- Replace with actual image if available -->

## Overview
This project analyzes UPS logistics operations using SQL queries on MySQL to clean data, detect delivery delays, optimize routes, assess warehouse and agent efficiency, track shipments, and create a KPI dashboard. Insights help reduce delays, improve routing, and enhance overall performance.

Key focus areas:
- **Data Sources**: Orders, Routes, Warehouses, Delivery Agents, Shipments Tracking.
- **Goals**: Identify delay patterns, recommend route optimizations, and evaluate performance metrics.

## Objectives & Tasks
1. **Data Cleaning & Preparation**:
   - Remove duplicates (none found).
   - Handle NULL traffic delays (none found; used route averages if needed).
   - Standardize dates (already in YYYY-MM-DD format).
   - Flag invalid deliveries (none found: Actual_Delivery_Date < Order_Date).

   

Queries--->
#DATABASE AND TABLE IMPORTING#

create database UPS;
use ups;
select * from orders;
select * from routes;
select * from warehouses;
select * from deliveryagents;
select * from `shipment tracking table` ;



#TASK--1-DATA CLEANING AND PREPARATION

#SUB-TASK 1- Identify and delete duplicate Order_ID records.  
select order_id,count(*) as Duplicates_Count from orders group by order_id having count(*)>1;

#SUB-TASK-2-  Replace null Traffic_Delay_Min with the average delay for that route.
select route_id from routes where traffic_delay_min is null;

#SUB-TASK-3- Convert all date columns into YYYY-MM-DD format using SQL functions.  
select order_date,expected_delivery_date,actual_delivery_date from orders where date(order_date)=order_date 
and date(expected_delivery_date)=expected_delivery_date and date(actual_delivery_date)<>actual_delivery_date;

select checkpoint_time from `shipment tracking table` where date(checkpoint_time)<>checkpoint_time;

#That is obvious now from above two queries that dates are already standardised#

#SUB-TASK-4-Ensure that no Actual_Delivery_Date is before Order_Date (flag such records).
select order_id,Order_Date,Actual_Delivery_Date, case when Actual_Delivery_Date<Order_Date then "Invalid Orders" 
else "Valid orders" end as Flag_orders from orders where Actual_Delivery_Date<Order_Date;
	

#TASK---2:DELIVERY DELAY ANALYSIS


#SUB-TASK-1-Calculate delivery delay (in days) for each order   
select order_id,warehouse_id,route_id,delivery_status,
greatest(datediff(actual_delivery_date,expected_delivery_date),0) 
as Delivery_Delay_Days from orders;

#SUB-TASK-2-  Find Top 10 delayed routes based on average delay days.

#Let's create another column with name Delay_Days and fill with using DateDiff & Greatest Function# 
select * from orders;
alter table orders add column Delay_Days int not null;
update orders set Delay_Days=greatest(datediff(actual_delivery_date,expected_delivery_date),0) 
where Delay_Days=0;	

select route_id,avg(delay_days) as Average_Delay_Days,count(*) as Number_Of_Orders from orders 
group by route_id order by Average_Delay_Days desc limit 10;

#SUB-TASK-3- Use window functions to rank all orders by delay within each warehouse. 

select order_id,warehouse_id,route_id, row_number() over(partition by warehouse_id order by delay_days) 
as Ranked_Warehouses_On_Delay_Days from orders;

#TASK---3:ROUTE OPTIMIZATION INSIGHTS

#SUB-TASK-1-For each route, calculate:  
# 1. Average delivery time (in days).
# 2. Average traffic delay. 
# 3. Distance-to-time efficiency ratio: Distance_KM / Average_Travel_Time_Min. 

SET GLOBAL sql_mode = (SELECT REPLACE(@@sql_mode, 'ONLY_FULL_GROUP_BY', ''));

select r.route_id,round(avg(datediff(o.actual_delivery_date,o.order_date)),2) 
as Average_Delivery_Time,round(avg(r.traffic_delay_min),2) as Average_Traffic_Delay,
round((r.distance_km/r.average_travel_time_min),2) as Distance_Time_Efficiency_Ratio 
from orders o join routes r on o.route_id=r.route_id group by r.route_id;

#SUB-TASK-2-Identify 3 routes with the worst efficiency ratio.  
select route_id,distance_km,average_travel_time_min,round((distance_km/average_travel_time_min),3) 
as Efficiency_Ratio from routes order by Efficiency_Ratio asc limit 3;

#SUB-TASK-3- Find routes with >20% delayed shipments.  
select route_id,count(*) as Total_Orders,sum(case when delivery_status="Delayed" then 1 else 0 end) 
as Delayed_Orders,round((sum(case when delivery_status="Delayed" then 1 else 0 end)/count(*))*100,2)
as Delayed_Shipments from orders group by route_id having Delayed_Shipments>20 order by Delayed_Shipments desc;

#SUB-TASK-4-[Recommendations: Prioritize optimization for:]

#Low efficiency + high delay %: [R016, R006, R008]
#Short distance but long travel time → Possible congestion/poor infrastructure.
#High traffic delay + delays: Routes with Traffic_Delay_Min >30 (e.g., R007=51, R014=58) + high pct_delayed.
#Actions: Reroute via alternatives, add agents(check Delivery Agents Avg_Speed/On_Time_Percentage) 
#Real-time traffic monitoring.


#TASK-4-Warehouse Performance 

#SUB-TASK-1- Find the top 3 warehouses with the highest average processing time.  
select warehouse_id,location,avg(processing_time_min) as Average_Processing_Time from warehouses
 group by warehouse_id order by Average_Processing_Time desc limit 3;
 
#SUB-TASK-2-Calculate total vs. delayed shipments for each warehouse. 
select Warehouse_ID,
COUNT(*) as Total_Shipments,
SUM(Delivery_Status='Delayed') as Delayed_Shipments
from orders
group by Warehouse_ID;

#SUB-TASK-3-Use CTEs to find bottleneck warehouses where processing time > global average.
with Avg_Process as(select avg(processing_time_min) as Avg_Process_Time from warehouses)
select * from warehouses where processing_time_min>(select Avg_Process_Time from Avg_Process);

#SUB-TASK-4-Rank warehouses based on on-time delivery percentage.
select o.warehouse_id,count(*) as Total_Orders,w.location,
round((sum(delivery_status="On Time")/count(*))*100,2) 
as On_Time_Delivery_Percentage,dense_rank()  
over(order by round((sum(delivery_status="On Time")/count(*))*100,2)desc) 
as Ranked_Warehouses from orders o join warehouses w on o.warehouse_id=w.warehouse_id 
group by o.warehouse_id,w.location;




#TASK-5-Delivery Agent Performance

#SUB-TASK-1-Rank agents (per route) by on-time delivery percentage
select agent_id,route_id,on_time_percentage,dense_rank() over(partition by route_id order by on_time_percentage desc) 
as Ranked_Agents from deliveryagents;

#SUB-TASK-2-Find agents with on-time % < 80%.
select * from deliveryagents where on_time_percentage<80 group by agent_id;

#SUB-TASK-3- Compare average speed of top 5 vs bottom 5 agents using subqueries.
select agent_id,avg_speed_km_hr,on_time_percentage from deliveryagents where agent_id in(select agent_id from 
(select agent_id from deliveryagents order by on_time_percentage desc limit 5) as top_temp_table)
 union all
 select agent_id,avg_speed_km_hr,on_time_percentage  from deliveryagents where agent_id in(select agent_id from 
 (select agent_id from deliveryagents order by on_time_percentage asc limit 5) as bottom_temp_table);
 
#TASK-6-Shipment Tracking Analytics
 
#SUB-TASK-1-For each order, list the last checkpoint and time.
select order_id,max(checkpoint) as Last_Checkpoint,max(checkpoint_time) as Last_Checkpoint_Time from `shipment tracking table`
group by order_id;

#SUB-TASK-2-Find the most common delay reasons (excluding None). 
select delay_reason,count(*) as occurrences from `shipment tracking table` 
where delay_reason <>"None" group by delay_reason
order by occurrences desc;
#SUB-TASK-2- Identify orders with >2 delayed checkpoints 
select order_id from `shipment tracking table` where delay_reason <>"None"
group by order_id having count(*)>2;

#TASK-7-KPI-DASHBOARD
#Calculate KPIs using SQL queries:  
#1.Average Delivery Delay per Region (Start_Location).  
#2.On-Time Delivery % = (Total On-Time Deliveries / Total Deliveries) * 100.  
#3.Average Traffic Delay per Route. 

#TASK-7-SUB-TASK-1-Average Delivery Delay per Region (Start_Location).

#SUB-TASK-1-Average Delivery Delay per Region (Start_Location)
select o.order_id,o.route_id,r.start_location,round(avg(o.delay_days),2) as Average_Delivery_Delay
from orders o join routes r on o.route_id=r.route_id
group by r.start_location;

#SUB-TASK-2-On-Time Delivery % = (Total On-Time Deliveries / Total Deliveries) * 100.
select round((sum(delivery_status='On Time')/count(*))*100,2) 
as On_Time_Delivery_Percentage from orders;

#SUB-TASK-3-Average Traffic Delay per Route.
select route_id,avg(traffic_delay_min) as Avg_Traffic_Delay 
from routes group by route_id;



Imp. Queries Results Screenshots---->>>>>

<img width="1920" height="1007" alt="Screenshot (372)" src="https://github.com/user-attachments/assets/7862002d-dee8-4914-aa59-3fcb04d9e375" />
<img width="1920" height="1017" alt="Screenshot (371)" src="https://github.com/user-attachments/assets/ffd5ffff-2820-400e-b638-15249a7be3c1" />
<img width="1920" height="1017" alt="Screenshot (370)" src="https://github.com/user-attachments/assets/7d41fca4-cd7d-4578-864c-2a5f3647ff55" />





 












 































