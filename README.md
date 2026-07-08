# Simulation Modeling

This repository contains assignments that were completed during the Simulation Modeling course (BANA 7030). This course provided an introduction into two types of simulations: Monte Carlo simulation and discrete event simulation. Each of these models serves a unique purpose:

- Monte Carlo models evaluate the impact of uncertainty on a decision at a single moment in time (i.e., What is the optimal order quantity? What is the probability that the project is over budget?)

- Discrete event models evaluate system operations over time (i.e., Which manufacturing station creates a bottleneck? On average, how long does a patient wait to see a doctor?)

However, both types of simulation allow for risk-free experimentation and exploration of "what-if" scenarios. This is incredibly valuable when time and cost make it infeasible to actually implement different solutions. Examples of Monte Carlo simulation were done in Python, while discrete event simulations were done in both Python and Arena, a drag-and-drop software to visualize system flow. 

## Assignment Description

The assignments for this course are organized into three categories: discrete event simulation, Monte Carlo simulation, and the final group project. 

### Discrete Event Simulation 

The discrete event simulation problems in Python were completed using the SimPy framework. This library utilizes four main concepts (environments, processes, events, and resources) to model systems and keep track of entities over time.

- GP Clinic Model

    - In this simulation, a patient arrives to the clinic, checks in with the receptionist, meets with the GP for a consultation, and if necessary, books a follow-up test. We want to keep track of the average time a patient spends in the queue at each of these steps, as well as the average utilization of the receptionist and the GP, in order to determine how the system can be improved in the future. To do this, we create a CSV file to store the results of every simulation run, which can then be used to calculate summary statistics and create visualizations. The two example charts below show the average time in queue and utilization of the GP for 100 runs of this simulation. Both the wait time and utilization for the GP are very high, meaning that patient appointment times may need to be adjusted or another GP may need to be brought in to alleviate the bottleneck.  

<p align = "center">
      <img width="350" height="300" alt="image" src="https://github.com/user-attachments/assets/aed98d9e-9e18-4f7f-b44d-16317e4a7fa5" /> <img width="350" height="300" alt="image" src="https://github.com/user-attachments/assets/edf03a10-ea6a-4147-b528-19afe0f0737f" />
</p>


- Post Office Model

  - In this simulation, a customer arrives to the post office and must wait in line until the clerk is available. Like the GP clinic example, we want to keep track of waiting time and clerk utilization to determine if more resources are needed. The results of 50 simulations are shown below. The wait time and utilization are not exceptionally high, meaning that the system is currently functioning well. 

<p align = "center">
    <img width="350" height="300" alt="image" src="https://github.com/user-attachments/assets/27df0cd3-f270-4e06-a989-c0d3a49659b3" /> <img width="350" height="300" alt="image" src="https://github.com/user-attachments/assets/32308a8e-b3db-48a9-a83e-00f43ba61f6f" />
</p>

- Weight Loss Clinic Model

  - In this simulation, a patient arrives to the clinic, meets with a nurse, and recieves testing. However, there is only one nurse available at the clinic, who must handle both of these steps. We keep track of the waiting time for the consultation and the testing for each patient. For this example problem, we ran the simulation one time, for a length of two hours. The average time spent waiting for a nurse was over 30 minutes, meaning only 4 patients fully completed their visit. In order for the clinic to run more efficiently, more nurses need to be brought in to handle the amount of patients.

### Monte Carlo Simulation

The Monte Carlo simulation problems were also completed in Python, but since they focus on a system at one moment in time, they do not require a special framework. Random numbers are generated to simulate the uncertainty in a scenario and many iterations are completed. Then, the results can be aggregated to show the average outcome, best and worst case scenarios, or probability values. 

- Airline Model

    - In this simulation, an airline is trying to determine the optimal number of reservations to book on a flight. The plane has a set number of seats, but inevitably, some people will no-show, which creates lost revenue for the airline. However, if the flight is overbooked, then the airline must pay to rebook customers on a new flight and deal with the loss of goodwill. The goal is to find the number of reservations that will minimize cost. The simulation indicates that the average cost for the airline is over $4,500 per flight. However, by using the optimization function, we see that the best number of reservations is 161, which creates a cost of $1,388.
 
- Apparel Model

    - In this simulation, a store is trying to determine the optimal order quantity for a clothing item. If the store does not order enough of the item, then they lose out on potential revenue. However, if they order too much and the items do not sell by the end of the season, then the store must salvage the items for less than they originally paid. The goal is to find the order quantity that will maximize profit. The simulation indicates that the average profit is around $6,300 and the plot below shows the relationship between quantity and profit. It appears that the optimal order quanitity is around 130 items.
 
<p align = "center">
    <img width="350" height="300" alt="image" src="https://github.com/user-attachments/assets/b12c3138-214e-4126-9270-2b6b28b7848d" />
</p>

- Movie Theater Model

    - In this simulation, a movie theater is trying to determine average daily revenue from ticket sales. The theater shows blockbuster and indie films, each with different demand and pricing distributions. Demand for blockbuster films is normally distributed, while ticket price is uniformly distributed. In contrast, demand for indie films is uniformly distributed, while ticket price is normally dstributed. After 1,000 iterations of the simulation are run, we see that the average daily revenue is $4,289.
 
### Final Project 

Finally, the final project for this course involved a discrete event simulation problem completed in Arena. We were tasked with creating a simulation based on our observations of a real-world system. We chose SafeShip NKY, a small business where one of our group members worked. Data was collected on customer arrivals, the type of services needed, and the time spent waiting for service to be complete. Based on these values, we developed an model of the system in Arena and tracked queue times and employee utilization. Then, we experimented with adding an additional clerk to the system to see if there would be a significant improvement in waiting times for future customers. Given that we did not see a large difference, our final recommendation was that the benefit of an additional clerk would likely not outweigh the cost. A compromise could be to hire a seasonal employee to help handle orders during the holidays, which are typically the busiest time of the year. 

- Since our group could only access the Arena software through a remote desktop, we unfortunately no longer have access to the simulation files, but the results of the project are summarized in the presentation included in this repository. 




