# Planets

![](https://github.com/tuomount/Open-Realms-of-Stars/blob/master/src/docs/images/planet.png)
Current image about planet view

FIXME: This text is plan for the game not the how it is going to be actually
implemented.

Planets have different types: Silicon world, Water world, Ice world, Iron world and Carbon world.
Planet type affects mostly how planet look likes, but it has minor effect on random event.
When colonizing new planet there is chance for random event. These events depend on planet types.

|Planet type|Lush|Paradise|MRS*|Lab|Factory|Temple|
|-----------|----|--------|---|---|-------|------|
|Silicon    | 0% | 0%     |25%|25%|25%    |25%   |
|Carbon     | 0% | 0%     |25%|25%|25%    |25%   |
|Ice        | 0% | 0%     |25%|25%|25%    |25%   |
|Iron       | 0% | 0%     |33%|33%|33%    |0%    |
|Water      |16% |16%     |16%|18%|16%    |18%   |

* MRS is Metal Rich Surface +1 for mining
* Lush mean Lush vegatation and planet produces 1 extra food
* Paradise planet produces 2 extra food
* Lab is ancient lab building on planet
* Factory is ancient factory building on planet
* Temple is ancient temple building on planet producing one culture.



Each planet can produce following commodity: Credits, production, metals, food, 
research and culture. Credits can be used to rush production, pay GBNC to fake military size,
pay maintenance cost or use in diplomacy. Production is something that is needed to make things. Metals are mined from the planet via mines and it can run out from the planet. Metal is required to make ships and planetary improvements. So building something on planet requires both production and metal. Food is something that most races require to survive. Sur plus food means that planet population grows. Research points are used to research new technology. Culture points are used to acquire sectors nearby the planet. More culture points planet has more sectors it will gain.

Planets also have attributes like Radiation, size and amount of metals in ground.
Most races have maximum limit amount of radiation they can sustain. Radiation
can be overcome building. Radiation level(1-10) can somewhat dropped
with planetary improvements. Planet size defines how many planetary improvements
can be fit to planet. Planet size is also the maximum number of population on planet. It can vary from 7 to 16. 
