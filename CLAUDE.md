# CLAUDE.md

Code of "Optimal Robotic Assembly Sequence Planning (ORASP)" (IROS 2024): the order in which to remove the connections
of a structure (reversed: assembly order) as a deterministic MDP over subsets of connections.

## Layout
- `AssemblyPlanning-GEAP.ipynb`: state graph (`recurGen`), Value Iteration, Dijkstra; reward with assembly zone (`Rcaz`).
- `AssemblyPlanning-DQN.ipynb`: nine structures, DQN training, random baselines, tabular Value Iteration; reward `RNOcaz`.
- `helpers.py`: network, replay memory and a copy of the functions (it does not import networkx).
- `RESULTS/DQN/*.json`: released DQN and random sequences (`Strat`) with rewards (`R`). No trained weights.
- In the code `H` is the structure and `G` the state graph (the opposite of the paper). Rewards are negative costs.

## Docker (replication, CPU only, no training)
```
docker build -t osrr/labicon__orasp-code:demo .
docker run --rm --init --network none osrr/labicon__orasp-code:demo
```
- `docker/run_cells.py`: runs unmodified notebook cells for one scenario (`<geap|dqn> <scenario> <out.json> [limit]`).
  Suffix `+free` empties the constraint dictionary, `+fig8` sets the constraint of Fig. 8.
- `docker/exact.py`: independent planner and reward (standard library).
- `docker/released.py`: replays the released sequences and compares them with the optimum.
- `docker/demo.py`: all checks of `docker/criterion.txt`; `full` adds Hubble (600 s limit) and all stored baselines.
