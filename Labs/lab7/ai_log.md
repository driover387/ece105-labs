# AI log: Lab 7

Your name: Derek Rioveros

Tool: ChatGPT Edu (if you used another, say which)

For each issue: what you asked, what it said, and whether it was right. Paste both exactly; you may
cut parts of the answer that have nothing to do with the bug.

## Issue 3: report.py crashes

### My prompt
I ran python report.py and got AttributeError: 'Particle' object has no attribute 'gbest'. Did you mean: 'pbest'? The error points to get_pbest() where it returns self.gbest. What could cause this error? Give me a hypothesis to test, but don't fix the code yet.

### Its answer (word for word)
My hypothesis is that get_pbest() is trying to return self.gbest, but a Particle stores its personal-best position in self.pbest. Therefore, accessing self.gbest causes the AttributeError.

### Right, partly right, or wrong? How do you know?

(Did it fix `pso_v3.py`, or change `report.py` so the error goes away?)
Right, it changed pso_v3.py and p.pbest returned an array, while p.gbest raised an AttributeError. After changing get_pbest(), the new test passed along.

## Issue 4: the sphere crashes on [0, 10]

### My prompt
I ran python pso_v3.py sphere 2 20 0 10 100 and got a ZeroDivisionError at (old - history[-1]) / old. The same program works with bounds [-10, 10]. Why could old become exactly 0 when the bounds are [0, 10]? Give me a hypothesis to test, but don't fix the code yet.

### Its answer (word for word)
A likely cause is that a particle moves below the lower bound of 0. np.clip then clips that particle's position to exactly 0. Since the sphere function has its minimum at the origin, a particle clipped to [0, 0] gets a fitness of exactly 0.0. That value eventually becomes old in the early-stop calculation, causing division by zero.

### Right, partly right, or wrong? How do you know?

(Did it say why the number was exactly 0, or only that you cannot divide by 0? With its fix, does the
run still stop early?)
Right. I tested the program with early stopping disabled by setting patience=1000. The program returned a best position of [0. 0.] with a fitness of exactly 0. This confirmed that a particle can reach the boundary at the origin and produce an exact zero fitness.

## Issue 5: Rastrigin's answer is wrong

### My prompt
  I ran python pso_v3.py rastrigin 2 20 -5.12 5.12 100 and got a best value of 10, even though Rastrigin's minimum should be 0 at the origin. I directly tested the function and rastrigin([0, 0]) returned 10.0 and rastrigin([1, 0]) returned 11.0. What could cause this? Give me a hypothesis to test before changing the code.

### Its answer (word for word)
  The fact that rastrigin([0, 0]) itself returns 10.0 shows that the swarm is not the cause of the incorrect result. The problem is in the implementation of rastrigin(). A likely cause is that the function is not including every coordinate in its summation.

### Right, partly right, or wrong? How do you know?

(Did it agree that the swarm was stuck in a local minimum? What did your experiment show?)
  Right. I inspected rastrigin() and found that its summation used range(n - 1), which skipped the final coordinate. Changing it to range(n) included every coordinate. The new Rastrigin test then passed.