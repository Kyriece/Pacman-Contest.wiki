This is the agent that we would stick with throughout the project, we approached development by ensuring that the most effective blocks of code we had saved from our originally Reflex Agent were re-implemented into this particular agent, specifically the defensive agents investigation code was derived from the original Reflex Agent. 
<br>
<img src="https://user-images.githubusercontent.com/79888502/197328430-8fe9c04c-9a08-49c9-bc82-61ce6314d9d1.gif" >
## Motivation
### Application
### Trade-offs
#### Advantages
* Can use multiple types of heuristics depending on the goal
* Evaluates all states in the routes to the goal state giving the agent a more informed approach.
#### Disadvantages
* Once a goal is set in it does not take into account anything else unless specified by the Heuristic used (or we override with a condition)
* Requires a lot of forethought to ensure each conditional goal is activated at the right time.
### Future improvements
* Implement a Stalking Function for the Agent when the defender variation is scared.
* Stall the Role Swap until the Offensive Agent Variation returns to the home team on it's own accord.
* Better resource management 
   * Save the power pellet only when pressured
   * Utilize the power duration more effectively (Prioritize nearby ghost as timer is about to expire)