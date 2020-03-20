This is a very naive implementation of a genetic algorithm to generate strategies for the iterated prisoner's dilemma.

And one of my first trials in python. So all code improvements are welcome (if anyone would ever stumble into this code)

To get started, some info:
the chromosomes are of length 15. Each representing a move based on the previous move of the opponent. So the own history is not taken into account (march 2020)
D: defecting or seen as 0 for index calculation
C: collaborating or seen as 1 for index calculation 

first position: initial move

next two: move if opponent's move was
D
C

next four: 'history' of opponent was
DD
DC
CD
CC

Next eight: 'history' of opponent was
DDD
DDC
DCD
DCC
CDD
CDC
CCD
CCC

starting with a population of 40, keeping the best 10 chromosomes, using mutation (10) and crossover (20) to create the next generation.

It's a simple first attempt. I hoped to get to a 'tit for tat' result but that was not the case
So my encoding was already a bit in that direction (since the own history was not taken into account for a next move)

All feedback is welcome.




