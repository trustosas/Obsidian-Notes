# 20 Nature-Inspired Algorithms (Not in the Paper)

Companion to *Meta-Heuristics Algorithms based on the Grouping of Animals by Social Behavior for the Traveling Salesman Problem* (Ruiz-Vanoye et al., IJCOPI 2012). Grouped by the paper's four clusters. Steps are simplified to the core loop. Where the metaphor borders another cluster, it is noted.

---

## Swarm algorithms (insects, zooplankton)

### 1. Glowworm Swarm Optimization (GSO)
- **Steps:**
  1. Place glowworms randomly, each carrying a luciferin level.
  2. Update luciferin from the fitness at the current position.
  3. Each worm finds brighter neighbors within its decision range.
  4. Move probabilistically toward one of them.
  5. Adapt the range to the local neighbor density.
- **Uses:** multimodal optimization, finding multiple optima at once, sensor and robot source localization.

### 2. Dragonfly Algorithm (DA)
- **Steps:**
  1. Initialize dragonflies and step vectors.
  2. Compute separation, alignment, cohesion, food attraction, and enemy distraction.
  3. Combine them into a step vector.
  4. Update positions.
  5. If no neighbors exist, use a Lévy flight.
- **Uses:** feature selection, engineering design, scheduling.

### 3. Grasshopper Optimization Algorithm (GOA)
- **Steps:**
  1. Initialize the swarm.
  2. Compute each grasshopper's social interaction force (attraction/repulsion) from its neighbors.
  3. Add the pull toward the best-so-far target.
  4. Shrink the comfort zone with a coefficient over iterations (exploration to exploitation).
  5. Update positions.
- **Uses:** structural design, neural network training, image segmentation.

### 4. Fruit Fly Optimization (FOA)
- **Steps:**
  1. Set an initial swarm location.
  2. Each fly searches randomly around it by smell.
  3. Estimate each fly's smell concentration from its distance to the origin.
  4. Evaluate fitness.
  5. The swarm flies by vision to the best fly's location.
  6. Repeat.
- **Uses:** parameter tuning for SVM or neural networks, forecasting.

### 5. Krill Herd (KH)
*Zooplankton-style; the paper's ZSA is the nearest cousin.*
- **Steps:**
  1. Initialize krill.
  2. Compute three motions: induced by neighbors, foraging, and random diffusion.
  3. Update positions.
  4. Apply crossover and mutation.
  5. Evaluate and keep the best.
- **Uses:** continuous benchmark optimization, power system problems, clustering.

---

## School algorithms (fish, marine animals)

### 6. Artificial Fish Swarm Algorithm (AFSA)
- **Steps:**
  1. Initialize the fish.
  2. Each fish tries four behaviors: preying, swarming, following, and random moving.
  3. Take the behavior that most improves fitness.
  4. Update a shared bulletin board with the best result.
  5. Repeat.
- **Uses:** TSP and routing, clustering, neural network training.

### 7. Fish School Search (FSS)
- **Steps:**
  1. Initialize the fish, each with a weight.
  2. Individual movement: each fish makes a small random step and keeps it if fitness improves.
  3. Feeding: weights update with the fitness gain.
  4. Collective-instinctive movement: all fish drift toward the successful steps.
  5. Collective-volitive movement: the school contracts if overall weight is rising, and expands otherwise.
- **Uses:** multimodal search, dynamic optimization, search-and-rescue-style robotics.

### 8. Salp Swarm Algorithm (SSA)
*Salps form chains in the ocean.*
- **Steps:**
  1. Initialize the salp chain.
  2. The leader moves around the food source (best solution).
  3. Followers move to follow the salp ahead of them.
  4. Decay the leader's step over iterations.
  5. Update the food source.
- **Uses:** feature selection, engineering design, energy system tuning.

### 9. Tuna Swarm Optimization (TSO)
- **Steps:**
  1. Initialize the swarm.
  2. Spiral foraging: tuna form a spiral around prey.
  3. Parabolic foraging: tuna follow the leader in a parabolic path.
  4. Switch between the two probabilistically.
  5. Update and keep the best.
- **Uses:** engineering constrained design, benchmark optimization.

---

## Flock algorithms (birds)

### 10. Cuckoo Search (CS)
- **Steps:**
  1. Initialize host nests (solutions).
  2. Generate a new solution by Lévy flight and replace a random nest if it's better.
  3. A fraction `pa` of the worst nests is discovered and abandoned.
  4. Replace the abandoned nests with new random ones.
  5. Keep the best nests.
- **Uses:** structural design, scheduling, TSP variants, feature selection.

### 11. Pigeon-Inspired Optimization (PIO)
- **Steps:**
  1. Map and compass phase: velocities update from the global best, with a decaying factor.
  2. Landmark phase: halve the population each iteration.
  3. Fly toward the center of the remaining pigeons.
  4. Stop when the iteration limit is reached.
- **Uses:** UAV path planning, formation control, image matching.

### 12. Crow Search Algorithm (CSA)
- **Steps:**
  1. Initialize crows, each with a memory of a hiding place.
  2. Each crow picks another crow to follow.
  3. If not detected, it moves toward that crow's hiding place.
  4. If detected, it goes to a random position.
  5. Update memory if the new place is better.
- **Uses:** engineering design, feature selection, power dispatch.

### 13. Harris Hawks Optimization (HHO)
- **Steps:**
  1. Exploration: hawks perch based on other hawks or random locations.
  2. Compute the prey's escape energy.
  3. Choose a besiege strategy: soft or hard, with or without progressive rapid dives.
  4. Update positions.
  5. Repeat.
- **Uses:** feature selection, engineering benchmarks, image thresholding.

### 14. Bird Swarm Algorithm (BSA-Meng)
- **Steps:**
  1. Initialize the birds.
  2. Each bird chooses one of three behaviors at random: foraging, vigilance, or flight.
  3. Foraging moves toward personal and global best.
  4. Vigilance moves toward the swarm's mean and away from others.
  5. Flight splits birds into producers and scroungers.
- **Uses:** numerical optimization, parameter estimation.

---

## Herd and pack algorithms (mammals)

### 15. Grey Wolf Optimizer (GWO)
- **Steps:**
  1. Initialize the pack.
  2. Rank wolves into alpha, beta, delta, and omega.
  3. Each wolf's new position is the average of moves guided by alpha, beta, and delta.
  4. Linearly decrease a control parameter (search to attack).
  5. Update the ranks.
- **Uses:** feature selection, load dispatch, scheduling, neural network training.

### 16. Whale Optimization Algorithm (WOA)
- **Steps:**
  1. Initialize whales.
  2. With probability, encircle the best solution, or search for prey using a random whale.
  3. Alternatively, move in a spiral bubble-net path.
  4. Reduce the control coefficient over iterations.
  5. Update the best.
- **Uses:** structural design, feature selection, image processing, power systems.

### 17. Spotted Hyena Optimizer (SHO)
- **Steps:**
  1. Initialize hyenas.
  2. Encircle the prey (best solution).
  3. Form a cluster of the best hyenas.
  4. Update each hyena's position toward the cluster.
  5. Attack by shrinking a control parameter.
- **Uses:** constrained engineering design, clustering.

### 18. Elephant Herding Optimization (EHO)
- **Steps:**
  1. Divide the population into clans, each with a matriarch (best member).
  2. Clan updating: members move relative to the matriarch.
  3. Separating: the worst males of each clan leave and are replaced randomly.
  4. Evaluate and repeat.
- **Uses:** benchmark optimization, clustering, knapsack-type problems.

### 19. Coyote Optimization Algorithm (COA)
- **Steps:**
  1. Split coyotes into packs.
  2. Find each pack's alpha and its cultural tendency (median).
  3. Each coyote updates from the alpha and the pack tendency.
  4. Birth: new pups combine parents' traits plus mutation.
  5. Age-based survival and occasional migration between packs.
- **Uses:** engineering design, energy optimization, scheduling.

### 20. Red Deer Algorithm (RDA)
- **Steps:**
  1. Initialize red deer, with males and hinds.
  2. Roaring: males update positions locally, and the stronger ones become commanders.
  3. Commanders fight stags, and the winners remain.
  4. Commanders form harems, with hinds assigned by strength.
  5. Mating produces offspring, and the best go to the next generation.
- **Uses:** scheduling, supply chain, benchmark optimization.

---

## Notes

- **Cluster borders:** Krill Herd and Salp Swarm are marine, and the paper's schools/swarms split blurs for them. Cuckoo Search is flock-adjacent because of the brood-parasite behavior, not flight dynamics.
- **TSP fit:** Most of these are continuous-space algorithms. For TSP you'd need a discrete encoding (permutations with swap/insertion operators), as the paper's PSO works do.
- **Easiest to implement first:** GWO, WOA, and Cuckoo Search have simple update rules and plenty of reference code.
