## Heuristic Experiments
### Food Safety
One heuristic we tried to implement was a food safety heuristic. The idea was that we could get the opponent's position, and the position of the food (that we need to eat). This would allow us to calculate the safety of food and incentivize our agents to go for safer food options. We did not end up applying this heuristic as we discovered that we can only get enemy positions if they were visible which would have severely hampered it's effectiveness.

We did consider trying to then base the heuristic on enemies’ last known location if they’re a ghost, avoiding that general area however this would come with its own complications (The need to store enemies positions and create a heat map that would cool or heat based upon how long ago they were seen). We deemed the difficulty to reward ratio not impactful enough and decided to move onto a different method.

This heuristic eventually became something we called the [cluster heuristic](https://github.com/RMIT-COSC1127-1125-AI22/contest-mdj2/wiki/Agent-Heuristics).

* Food Safety Heuristic -> Partition Heuristic -> Food Cluster Heuristic

### Partition Heuristic
This heuristic simplifies the map by clustering chunks of coordinates together. We then give these clusters values on desirability based on the features present within them; such as food presence and enemy presence. 

<img src="https://user-images.githubusercontent.com/79888502/197329002-810c827a-d5be-450e-b518-9dc6595fe750.png">
<br>Grid view of the map, red dots represent food, numbers represent ‘desirability’ of chunks
<br><br>
Initially we wanted to be able to split the map into n-sized blocks based on the size of the map. This turned out to be a much more complicated task then initially percieved to be, even with help available online. We still wanted to actualize the idea and see how it would help the performance of our agents, so we settled with splitting the map into 4-equal sized chunks and worry about n-sized blocks later on.

Once we were able to give each chunk a score (based on food), we had to determine how the agent would utilize this information. Whilst at the time we were stumped as to how to incentivise the agent at the time, in retrospect we could have just divided the action so that $A = A/s(chunk)$, which would decrease the cost of the move. ((A = Cost of Action, s(chunk) = score of that chunk))

This would come with its own limitations however as if the food is evenly spread, it would become redundent, if not destructive where it would cause the agent to run laps between the sectors. 

Additionally, we struggled in developing a way to keep track of enemies last locations, so we moved onto a much more simpler method, the **Food Cluster Heuristic**

### Food Cluster Heuristic

Our next approach would cluster food based on the count of food local to the foods location within 1 space. This does not include itself. This was the approach we ended up implementing. Before embarking upon developement, we believed that this heuristic would have been beneficial because it would allow the agent to quickly grab alot of food, and reduce the risk of being stuck in the midline with few points.

<img src="https://user-images.githubusercontent.com/79888502/197330521-b1c1af70-fab0-4b70-bded-61c9de8e5f8d.png"><br>

To calculate the cost of going to a particular food using this heuristic, we would use $A = A/f(foodpos)$. Where A = Action, and f(foodpos) = the cluster value of that foods position.

Whilst testing the effectiveness of the food cluster heuristic against manhatten distance, the results were indifferent. This could be due to the limitation of only 1 map, or only the baseLineTeam available to test against. To fully test the effectiveness, we should have utilized the tournament testing earlier in developement. 

### Riskmap
During the development of the [dead-end heuristic](https://github.com/RMIT-COSC1127-1125-AI22/contest-mdj2/wiki/Agent-Heuristics#dead-end-heuristic), a risk map heuristic was an alternative variation of it, It was at one point fully implemented however it was determined to be less effective than the completed dead-end heuristic and was thus scrapped.

Below is an image of the 'risk' factor of each enemy tile the more risky the tile the darker it will be.

![Riskmap Image](https://user-images.githubusercontent.com/69831152/196908232-3defecf6-0292-49fe-91d4-0064aa5c6d6f.png)

You can see some of the code in [this](https://github.com/RMIT-COSC1127-1125-AI22/contest-mdj2/commit/b3fa036a663f9a4c26827dea0780c4e6295cac1b) commit, it involved iterating throughout the enemy spaces and identifying how many walls there were and assigning it a value.



 