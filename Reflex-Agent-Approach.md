_To first understand the environment better our team opted to create a Reflex Agent first to test how well we can implement an evaluation function with limited knowledge of the environment, this agent would eventually be phased out to be replaced by one of the other methods we would explore._

Originally as our team was quite familiar with Reflex Agents we decided to go for a variation of one that would have been influenced by a value weight system, much like the baseline agents that we used for testing.

We eventually discovered that the Reflex Agent we created while able to win games over 80% of the time fell short in point collection, it was unable to keep an average score higher than 5 points, which resulted in a very low average score.

This agent was submitted for the preliminary, which yielded ~40th and ~20% Points collected.

We eventually decided that we could create a Reinforcement Learning Agent and have it train on both the baseline and our older agent to improve our placement and score for the final contest.

<img src="https://user-images.githubusercontent.com/79888502/197328180-6310106e-5385-4410-9e5b-5101167a44c1.gif" >

## Motivation
Very simple evaluation function based on the current state and the actions available to the agent, modified by a basic value-weight system.
### Application
### Trade-offs
#### Advantages
* Simple to implement
* Easy to modify and see changes in action
#### Disadvantages
* Doesn't take observed history into account
* Can only evaluate one action based on the current state
* Shortsighted
### Future improvements
* Some of the Improvements made with the A* agent that were not a result of Heuristics could potentially be applied to this type of Agent.