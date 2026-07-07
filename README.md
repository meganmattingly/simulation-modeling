# Simulation Modeling

This repository contains assignments that were completed during the Simulation Modeling course (BANA 7030). This course provided an introduction into two types of simulations: Monte Carlo simulation and discrete event simulation. Each of these models serves a unique purpose:

- Monte Carlo models evaluate the impact of uncertainty on a decision at a single moment in time (i.e., What is the optimal order quantity? What is the probability that the project is over budget?)

- Discrete event models evaluate system operations over time (i.e., Which manufacturing station creates a bottleneck? On average, how long does a patient wait to see a doctor?)

However, both types of simulation allow for risk-free experimentation and exploration of "what-if" scenarios. This is incredibly valuable when time and cost make it infeasible to actually implement different solutions. Examples of Monte Carlo simulation were done in Python, while discrete event simulations were done in both Python and Arena, a drag-and-drop software to visualize system flow. 

## Assignment Description

The discrete event simulation problems in Python were completed using the SimPy framework. This library utilizes four main concepts (environments, processes, events, and resources) to model systems and keep track of entities over time. *more description here*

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




