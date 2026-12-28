add this to the chart, remember to update .agents as always

---
Context ("this" refers to the answer to the previous message, which was):

I'm working on how the chart associate to each island an island_id. the problem is 1- chart first place the island, which means it assign to some cells chose at random but considering only candidates cells (no corner cells, nor neighbour of corner, no cells outside the map) and using the shape which each island return from island01::shape(), and each time it place an island candidates cells reduce to candidates \ {all cells with  distance up to 2 from every island cell already placed} 2- the chart places rocks, cliffs, treasure etc.. 3-clues are formulated and  island are actually instanciated. my problem is, i need to link an island Id to place the cells as (Cell,Terrain::Island(IslandId)) well before creating the islands (on step 3). I was thinking, the chart decides the ShipId and assigns them as a BTreeMap<Island,island_id> but i cannot create an island at stage 1. how can i link island_id to island that are not yet constructed
