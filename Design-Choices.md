# Design Choices

Summary of your design choices
### General Comments
* Agent Role Swapping when one agent dies

### Comments per topic
### Offense
Enemy Defender Duping
When trying to infiltrate enemy territory, if there is a ghost in its current path, it will attempt to find another path on the other side of the map
<img src="https://user-images.githubusercontent.com/79888502/197161865-111dcfb8-3ed8-4c39-81e8-1b29774158d9.gif" alt="duping" width="600"/>
#### Enemy Territory Evacuation (avoid losing points to time outs)
If the agent has food near timeout, he will prioritize scoring
#### Sneaking Food Grab while Chased (Calculating if possible to get any extra food while being chased)
While a ghost is visible to the agent, the agent will consider if it can safely grab a piece of food before the ghost can close the distance<br>
<img src="https://user-images.githubusercontent.com/79888502/197160405-f3dbe8d7-161f-41ef-b5fc-6b8b899de399.gif" alt="sneaky" width="600"/>
#### Power Pellet Usage (Using a power pellet when possible but only when we're being chased)
The Agent would prioritize the pallet if it was under pressure by enemy ghosts
<br>
<img src="https://user-images.githubusercontent.com/79888502/197157168-709d6bd3-e8fc-4334-8d05-e9d31320f0c0.gif" alt="pellet" width="600"/>
### Defense
### Investigating Area near missing food
The defense agent will investigate the nearest food of the last eaten food <br>
<img src="https://user-images.githubusercontent.com/79888502/197166044-c7c1d92d-2ed6-4d75-a37b-10a0c7281166.gif" alt="defense" width="600"/>
* Move to random team entry positions (informed based on food count in general area)
* Chase down Enemies if seen
* When Scared become a temporary attacker