# Lab 7: answers

Your name: Derek Rioveros

For each issue, fill in Reproduce to Confirm **before** you change any code. Then fix it and test it.

## Issue 3: report.py crashes

- Reproduce (the command, and the last line it printed):
- Where (the lowest frame: file, line, and the code on that line):
  I ran python report.py. The program crashed with an AttributeError saying that the Particle object has no attribute gbest.
- Hypothesis (one sentence):
  Reading the traceback from the bottom up, the error occurred in get_pbest() in pso_v3.py. The method tried to return self.gbest, but the Particle object did not have a gbest attribute.
- Confirm (an experiment of 1 to 3 lines, and what it printed):
  The AI suggested that get_pbest() was accessing the wrong attribute. A particle stores its personal best position as pbest, so the method should be accessing self.pbest instead of self.gbest.
- Fix (the line before, and after; which file?):
  I created a Particle and tested both attributes. print(p.pbest) returned an array, while print(p.gbest) raised an AttributeError. This confirmed that pbest exists on a Particle but gbest does not.
- Test (its name; it failed before the fix, and passes after):
  I added test_get_pbest() to test_pso_v3.py. Before the fix, pytest gave 1 failed, 5 passed, and the new test failed with the same AttributeError. I changed return self.gbest to return self.pbest in get_pbest(). After the fix, the new test and the original tests passed.

## Issue 4: the sphere crashes on [0, 10]

- Reproduce (the command, and the last line it printed):
python pso_v3.py sphere 2 20 0 10 100
ZeroDivisionError: float division by zero

Where (the lowest frame: file, line, and the code on that line):
pso_v3.py, line 126, in pso_solve:
if (old - history[-1]) / old < tol:

Hypothesis (one sentence): why is the number you divide by exactly 0?
A particle can move below the lower bound and np.clip clips its position to exactly [0, 0], which gives the sphere function a fitness of exactly 0.0.

Confirm (an experiment of 1 to 3 lines, and what it printed):
I temporarily set patience=1000 and ran python pso_v3.py sphere 2 20 0 10 100. It printed best x = [0. 0.], f(x) = 0, iterations run: 100.

What should the early stop do when the best value is exactly 0, and stays 0?
It should stop early without trying to divide by zero because the best value has not improved.

Fix (the line before, and after):
Before: if (old - history[-1]) / old < tol:
After: if old == 0 or (old - history[-1]) / old < tol:

Test (its name; it failed before the fix, and passes after):
test_early_stop_at_zero — it failed with a ZeroDivisionError before the fix and passed after the fix.

## Issue 5: Rastrigin's answer is wrong

Reproduce (the command, expected value, and actual value):
I ran python pso_v3.py rastrigin 2 20 -5.12 5.12 100. The program returned a best value of 10, but Rastrigin's minimum should be 0 at the origin.

Hypothesis:
The problem is in the rastrigin() function itself rather than the swarm getting stuck.

Confirm:
I directly evaluated the function with:
rastrigin(np.array([0., 0.])) → 10.0
rastrigin(np.array([1., 0.])) → 11.0
Since Rastrigin should return 0 at [0, 0], this showed that the function itself was calculating the wrong value.

Cause:
The summation used range(n - 1), so it skipped the last coordinate of the input.

Fix (before and after):
Before: for i in range(n - 1)
After: for i in range(n)

Test:
test_rastrigin failed before the fix because rastrigin([0, 0]) returned 10.0 instead of 0.0. After changing range(n - 1) to range(n), the test passes.

## Three questions

1. Issue 3's bug was in `pso_v3.py` from the start, yet every run and all five of Wednesday's tests
   passed. Why?
2. Issue 4: how can the best value be exactly 0.0? Why does the same run on [-10, 10] never crash?
3. Issue 5: the user guessed a local minimum. What showed that the swarm was not stuck?
