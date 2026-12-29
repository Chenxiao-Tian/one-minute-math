# One Minute Math

**What do five tries buy you?** · Chenxiao Tian

Suppose you’re choosing a coding assistant. It solves half your test problems on the first try. Your teammate suggests giving it five tries per problem. How many of the original failures would that fix?

[Read the Python notebook](./Five_Tries.ipynb) · [Run a copy in Colab](https://colab.research.google.com/github/Chenxiao-Tian/one-minute-math/blob/main/Five_Tries.ipynb)

![Three systems with 50 percent first-try success reach 96.875, 70.475 and 50 percent within five attempts.](./Five_Tries.png)

## Three answers to the same question

Assume you have a reliable test that recognizes a correct solution. Each problem gets up to five independent attempts with a fixed chance of success on that problem. The examples are hypothetical.

**96.875% · Every problem is a coin flip.** The chance of missing all five tries is 1 in 32. So 31 of the 32 equally likely sequences contain a success.

**70.475% · Some problems are harder.** Half the problems have a 90% chance of success per try and the other half have a 10% chance. The chance of five misses is the average of 0.1⁵ and 0.9⁵. That leaves a failure rate of 29.525%. Almost all the remaining failures come from the hard group.

**50% · The same problems always fail.** The assistant always solves half the problems and always misses the other half. Four extra tries fix nothing.

A first-try average hides which problems keep failing. Before paying for extra attempts, ask how many failures they actually rescue and whether the user can identify the winning answer.

## Try it in Python

The calculation below uses only the standard library. Every entry represents an equally common kind of problem.

```python
from statistics import mean

def solved_within(probs, k):
    return mean(1 - (1 - p)**k for p in probs)

for pair in [(0.5, 0.5), (0.9, 0.1), (1.0, 0.0)]:
    print(pair, f"{solved_within(pair, 5):.3%}")
```

The [notebook](./Five_Tries.ipynb) adds a small evaluation log. Score the first few runs in order, then compare with a uniformly chosen subset of runs. Set the final cell’s gap to 0, 0.4, or 0.5 to reproduce the chart. Python 3.8 or newer is sufficient for the calculations. Only the chart needs Matplotlib.

The random-subset calculation follows equation 1 of [Chen et al., Evaluating Large Language Models Trained on Code](https://arxiv.org/abs/2107.03374). All task data here are synthetic.

## Keep exploring

If someone on your team is comparing AI tools, feel free to send them this example. Have a question about the math? [Open a discussion as an issue](https://github.com/Chenxiao-Tian/one-minute-math/issues/new) using only public or synthetic examples.

[More writing from Chenxiao](https://princetonainewsletter.substack.com/)

## Support One Minute Math

These notebooks are free. If you found this lesson useful, a $5 tip toward the next one is always appreciated and entirely optional.

**Zelle (U.S. mobile)** · `6099337350`

Please use Zelle only if you know and trust the recipient. Check the name your bank shows before sending, and keep payment details out of public issues.
