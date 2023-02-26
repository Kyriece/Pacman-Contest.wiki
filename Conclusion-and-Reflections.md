## Challenges
### Identifying the correct approach
We spent alot of time trying to make the old reflex agent compatible with the new rules of tournament pacman. This was likely due to the **pressure of the preliminary** since we started rather late, meaning we were hesitant to attempt a new approach. This resulted in an unsavoury score for the preliminary. 

We learned from this moving forward, ensuring that **when undertaking a specific type of agent**, we first look at its **scope and reward ratio**. This was applied after we spent a significant amount of time trying to get the Reinforcement Learning agent working. We thought this was a good idea, as Jarrod had previous experience in Machine Learning. Once we discovered that the scope was quickly growing out of proportion, we considered alternative solutions that we were both confident in.

We ended up with the **A* approach** over others as we found that it generally was considered one of the better algorithms (vs mini-max). We were happy with how our agent turned out. For the latest tournament tests available we were able to score >70%, and placed 10th in one of the tournaments!
 
### Identifying significant attributes
When we were fine-tuning our agent, at a certain point in development anything we tried to modify would have an insignificant influence on the agents overall score. An example of this is the **foodcluster heuristic**. Whilst it took some time to develop the recursive function, and applying it so that it can influence agent behaviour, **testing showed an insignificant influence** on the agents average score.

This could be due to multiple reasons such as it not being correctly implemented (many cases still use the manhatten distance) or the restriction of not being able to test edge cases on the map (Map provided would likely not be a good test case). Of course, we had the testing tag available to us which we tried to use to our best advantage, however we believe that we ran short on time to fully make a confident stance on its effectiveness.
 
## Conclusions and Learning

### Deadline Management
We could have utilized the testing available much more effectively. This would have helped us identify what new modifications or heuristics were significant enough to continue pursueing. 

### Python
This assignment has by-far been the most python intensive assignment we've worked on. We've learned so much about how to handle lists, maps, recursive functions and much more in python thanks to this assignment.

## Future work
### Furthering the investigation into the reinforcement agent approach
Whilst we are proud of our current agent and the performance its provided, we still believe that **Reinforcement Learning has far more potential**. We believe this to be the case because an agent which can learn from other agents and itself will outperform any algorithm or human. Our favourite example of this is OpenAI for Dota 2. It applies to this case where its a team of AI competing, however in this case it is competing against the worlds best team, in one of the most resource, micromanaged, positional games available today. https://www.youtube.com/watch?v=pkGa8ICQJS8   