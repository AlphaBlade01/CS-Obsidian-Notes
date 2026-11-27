**Definition:** A search problem with a preference governed by an objective function to be optimised

**Candidate Solution:** A complete assignment of values to all decision variables
**Solution Space:** Set of all possible candidate solutions
**Fitness:** Evaluation of a candidate solution by the objective function
## Evolutionary Algorithms
- Maintains a population of candidates in parallel
- Gives poorer solutions a small probability of surviving
- Recombines multiple solutions and applies tweaks
**Solution representation:**
- **Bit (Gene):** Individual variable/feature in the bitstring
- **Bitstring (Chromosome):** Encoded representation of candidate solution
### Algorithm
1. **Initialisation:** Randomly generate a population of candidate solutions
2. **Evaluation:** Compute fitness score for each bitstring using objective function
3. **Termination check:** Return highest quality bitstring if stopping criteria met
4. **Selection:** Pick best bitstrings to generate offspring candidate solution
	- **Fitness-proportionate selection:** Probability of selection $\propto$ Fitness
	- **Tournament selection:** Select best candidate from randomly selected subset of solutions
5. **Variation:** Apply search operators to create new candidate offsprings
	- **Crossover:** Combines genetic material from two bitstrings
	- **Mutation:** Flip bits with a small random probability
6. **Offspring Evaluation:** Calculate fitness score of offspring bitstrings
7. **Maintenance:** Remove low performing bitstrings to maintain a fixed population size
8. Repeat
