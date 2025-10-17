# LAB1 - KNAPSACK PROBLEM

This repository contains my solution to **LAB 1**, as specified by Professor Giovanni Squillero.  
The task involves solving the Multi-Knapsack Multi-Constraint Knapsack problem using local search techniques discussed in class.

## Approach

The solution is represented by a vector of size `NUM_ITEMS`, where each index indicates the assigned knapsack (`0...NUM_KNAPSACKS-1`) or `-1` if the item is not assigned to any knapsack.

The cost function was computed taking into account the values of the items in the knapsacks (without consideration of the feasibility of the solution, which is handled separately); the object is to maximise this cost (this is perhaps a bit opposite to typical nomenclature, in which the cost is the one to minimize, and fitness to maximise, but I wanted to use the professor's same idea).

The objective (cost) function maximizes the total value of items in knapsacks, while feasibility is handled separately.  
Though the term “cost” is used, it functions as a fitness measure to maximize, following the professor’s convention in lecture.

## Methods

- Initialization: 
  - `empty_initialization()` — all knapsacks empty  
  - `greedy_initialization()` — metaheuristic start point  

- Tweak Functions: 
  - `tweak()` — basic hill-climber neighbor generation  
  - `tweak2()` — improved version as per Professor's Squillero's code on Github 

- Local Search: 
  - Basic Hill Climber  
  - Simulated Annealing (SA)  
 
Each method combination was tested and compared. Output graphs plot the evolution of the general cost function; however, the 'best_cost', i.e. the best feasible cost, is printed separately. 
This printing function was also taken by Professor Squillero, but particular modifications to the structure of the printing were handled by an LLM, as explained in the code.

## Running Notes

I have added the NUM_RUNS parameter to initialize several instances of the problem variables, and to verify that the codes behave similarly for different configurations; however it has been initialized to 1, mainly to avoid too many graphs be printed at correction time.

For the third test case, only `greedy_initialization()` is active, as with empty initialization it took too long (>10min) for the code to actually complete, and again, I did not want too much overloading at correction time; however, the `empty_initializaiton()` code has been simply commented out, and can be put back on the code at any time.

Higher iteration counts (>30k) would improve convergence (mainly for the third test problem) but were limited for runtime considerations.

## Results Summary

As predicted, `tweak2()`, being the more powerful tweak thanks to the added randomicity in the fucntion, is often, but not always, characterized by a faster convergence.

Simulated Annealing, as opposed to the Vanilla Hill Climber, is characterized by a 'scatter-like' plot, especially early on, reflecting its acceptance of worse solution (exploration phase)

Greedy initialization generally yields better performance and faster convergence than empty initialization, both in terms of final best cost, and historical best cost.

## Copyright
The codes were taken from professor's Squillero github at: https://github.com/squillero/computational-intelligence/tree/master (specific repositories mentioned in code), as well as from his slides; an LLM model was used with the printing functions as I was not able to solve a problem in that stage on my own.