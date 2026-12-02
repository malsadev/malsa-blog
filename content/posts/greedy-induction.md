+++
date = '2026-11-16T21:53:54-05:00'
draft = true
title = 'Greedy'
+++



Introduction to Greedy algorithms and a look at one proof technique
# What is Greedy?

Greedy algorithms are a type of algorithm that makes locally optimal choices to build the solution to the problem. By "locally optimal", I mean that the algorithm doesn't seem to consider previous choices when choosing a particular item to build the solution. It solely picks based on a criterion called the "Greedy Criterion." Often in practice, we have to transform the input somehow such that the algorithm makes its locally optimal choices in a way that produces an optimal solution at the end.

There are many problems that can be solved using a greedy approach with surprisingly efficient runtimes. One famous problem which can be solved using a Greedy approach is the Knapsack problem which we will study here.

# Knapsack Problem

The Knapsack problem is an old problem that traces its roots to the 19th century, when it was first formally studied by mathematician George Mathews. It's defined this way:

Given a series of objects each with a weight and a value, and given a maximum allowable weight, choose the objects or parts thereof that yield the maximum value under the allowable weight. Throughout, we assume every value is non-negative ($v_i \geq 0$) and every weight is positive ($w_i > 0$).

An interesting tidbit about this problem is that it was directly related to WW1, when people tried to figure out how to load planes with most value under strict weight limits. 

OK, let's leave that aside and dig into how this can be solved.

# Burden of Proof
The knapsack problem is a simple problem to formulate, but it's not immediately clear how you should
pick the objects, and it's even less clear how to prove that a given approach yields the optimal solution always (as is the case for many problems). For example, do you proceed with picking the most valuable objects until you reach the maximum weight? Or maybe you focus on the weights and decide to pick the objects with the least weights until you reach the maximum weight? 

To prove that an approach does not work, all you have to do is find a case where the optimality does not hold.

### Example where picking most valuable objects first does not work


$$
W = 10
$$

$$
\begin{array}{c|ccc}
i   & 1  & 2  & 3  \\ \hline
v_i & 10 & 9 & 9   \\
w_i & 10 & 5 & 5 
\end{array}
$$

You can see very clearly here that, using our strategy, we will pick the most valuable object $i_1$, and then we will have exhausted all our available weight $W$ and only gotten $v_1 = 10$ whereas we could have picked two objects with lesser value and lesser weight individually and still meet our weight threshold while ending up with a larger total value $v_t = 9 + 9 = 18$.

Now you might say that the correct strategy is picking the objects with the lesser weights first which intuitively means trying to pack as many objects as possible given $W_{max}$. 

Consider the input:

$$
W = 10
$$

$$
\begin{array}{c|ccc}
i   & 1  & 2  & 3  \\ \hline
v_i & 10 & 4 & 4   \\
w_i & 10 & 5 & 5 
\end{array}
$$

It seems that the new strategy will not work because it will force us to pick the two objects with the smaller weight and end up with a smaller total value than if we had proceeded with picking the most valuable object.

So neither strategy works. The trick to the solution is to actually pick the objects with the most value density first. The value density is defined as $\frac{v_i}{w_i}$.

If you sort the items using the value density as a key, and pick objects with higher densities first, it turns out that this strategy produces an optimal result always.



## Proof for greedy algorithms
Most of the time, there is a specific recipe to follow when you want to prove that a greedy approach is optimal. It involves arguing that when an optimal solution exists, the solution built by the greedy approach is at least as good as the optimal solution. Concretely this means that we imagine an optimal solution exists, we study its structure and derive some properties about the solution. Then, we reason that those properties hold for the greedy solution as well.

This is easier said than done. I think the most difficult part is discovering those properties. To me, this is like pulling a rabbit and a pigeon out of a hat.

For example, in the case of the proof for the Knapsack problem, some properties of an imaginary optimal solution could be the following:



$$\sum_{i=1}^{n} y_iw_i = W_{opt} \leq W_{max} $$
$$\sum_{i=1}^{n} y_iv_i = V_{opt} $$

where $ 0 \leq y_i \leq 1 $ denotes how much of object $i$ the optimal solution took.

And some properties for the Greedy solution could be the following:


$$\sum_{i=1}^{n} x_iw_i = W_{greedy} \leq W_{max} $$
$$\sum_{i=1}^{n} x_iv_i = V_{greedy} $$

where $ 0 \leq x_i \leq 1 $ denotes how much of object $i$ the greedy solution took.
<!---->
<!-- What if for example, the maximum allowable weights is so large, then even if we end up taking all objects, we still have left-over weight? -->
<!---->
<!---->
<!---->
<!-- The way we deal with this "apparent" flaw in the reasoning is by considering two types of the possible greedy solutions. For example, it could be that the W is too large that we might as well take -->
<!-- all the objects. If we add a note to handle this scenario, then Property 2 is correct. -->
<!---->
<!-- The reason we're able to say this is that when the greedy solution returns all objects, then it can't get any more optimal than this. Therefore the greedy is optimal. -->
<!---->
<!---->
<!-- $$\sum_{i=1}^{n} x_iw_i = W $$ -->
<!-- $$\sum_{i=1}^{n} y_iw_i \leq W $$ -->
<!---->

The idea of the proof is to argue $V_{greedy} \geq V_{opt}$ but with the properties derived, there really isn't much we can do. So we have to work harder.


## Proof

One important question we have to ask is what happens when $ W \geq \sum_{i=1}^{n} w_i $? How should the solution look when the maximum allowable weight is large enough that we don't really have to care about how to break up the objects? Obviously, we could just take all the objects, and that would be optimal. In fact, that is what our greedy solution will produce. It will look like this:

$$\sum_{i=1}^{n} 1v_i = V_{greedy} = V_{opt} $$

So here we established that when the weight is large enough, the greedy solution will be the same as the optimal solution. Now we have to study the structure of the Greedy solution when $W$ is not large enough. In fact, that allows us to derive some properties that will be useful in proving $V_{greedy} \geq V_{opt}$.

Necessarily, the greedy solution will look like this:

$$\sum_{i=1}^{n} x_iw_i = W_{greedy} = W_{max} \geq W_{opt} $$
$$\sum_{i=1}^{n} x_iv_i = V_{greedy} $$

Intuitively, this means that if the maximum weight is not large enough, the greedy solution will use up all of it to build its solution, which allows us to establish that the weight produced by the greedy solution
 will necessarily be greater than or equal to the weight produced by the optimal solution (when weight is not large enough).


Now, if we sort the greedy solution based on value density $\frac{v_i}{w_i}$ in descending order, we can derive some new properties that turn out to be important for the proof. Note that sorting doesn't cause any loss of generality.

Here is what the greedy solution looks like after sorting:

$$\sum_{i=1}^{j-1} 1w_i + x_jw_j  + \sum_{i=j+1}^{n} 0w_i = W_{greedy} = W_{max} $$
$$\sum_{i=1}^{j-1} 1v_i + x_jv_j  + \sum_{i=j+1}^{n} 0v_i = V_{greedy} $$

where $ 0 \leq x_j \leq 1 $ denotes how much of the $j-th$ object was taken. The $ j-th $ object is the last object we were able to take before exhausting $W_{max}$.


Now you might ask why on earth we're defining these constructions. It seems useless, doesn't it? In fact, it allows us to derive some new properties, using basic algebraic manipulation and basic properties of multiplication and inequalities, that ultimately prove $V_{greedy} \geq V_{opt}$.

which is the same as proving:


$$    \sum_{i=1}^{n} (x_i-y_i)v_i \geq 0 $$
While you're reading the proof for the following lemma, keep these properties in mind.

1. $ \frac{v_i}{w_i} \geq \frac{v_j}{w_j} $ because the items are sorted based on density
2. if $ a \geq b $ and $ c \geq 0 $ then $ ca \geq cb $
3. if $ a \leq b $ and $ c \leq 0 $ then $ ca \geq cb $


The next step in the proof is to establish a lemma that guarantees us the following:

$$\sum_{i=1}^{n} (x_i-y_i)\frac{v_i}{w_i}w_i \geq \sum_{i=1}^{n} (x_i-y_i)\frac{v_j}{w_j}w_i $$

You will see that if we are able to prove this, we can factor out the $\frac{v_j}{w_j}$ like so:


$$\sum_{i=1}^{n} (x_i-y_i)\frac{v_i}{w_i}w_i \geq \frac{v_j}{w_j}\sum_{i=1}^{n} (x_i-y_i)w_i $$ which will immediately allow us to conclude the next line using the property $\sum_{i=1}^{n} (x_i-y_i)w_i \geq 0 $

$$\sum_{i=1}^{n} (x_i-y_i)\frac{v_i}{w_i}w_i \geq \frac{v_j}{w_j}\sum_{i=1}^{n} (x_i-y_i)w_i \geq 0 $$ which is the same as:

$$\sum_{i=1}^{n} (x_i-y_i)\frac{v_i}{w_i}w_i \geq 0 $$ which is the same as:


$$\sum_{i=1}^{n} (x_i-y_i)v_i \geq 0 $$



The greedy-opt difference summation can be broken up as follows:


$$\sum_{i=1}^{n}(x_i-y_i)v_i = \sum_{i=1}^{j-1} (x_i-y_i)v_i + (x_j-y_j)v_j  + \sum_{i=j+1}^{n} (x_i-y_i)v_i $$


Now if we look at the first term:

$$ \sum_{i=1}^{j-1} (x_i-y_i)v_i = \sum_{i=1}^{j-1} (x_i-y_i)v_i\frac{w_i}{w_i} =  \sum_{i=1}^{j-1} (x_i-y_i)\frac{v_i}{w_i}w_i $$

Since the objects are sorted based on value density, we can say $ \frac{v_i}{w_i} \geq \frac{v_j}{w_j} $ for all $ 1 \le i \leq j -1$.
We also know that $ x_i-y_i \geq 0$ for all $ 1 \le i \leq j -1$ since $x_i = 1$  and $ 0 \leq y_i \leq 1$ for all $1 \leq i \leq j -1 $.

So we can safely say that:

$$ \sum_{i=1}^{j-1} (x_i-y_i)\frac{v_i}{w_i}w_i   \geq \sum_{i=1}^{j-1} (x_i-y_i)\frac{v_j}{w_j}w_i  $$


Now let's look at the second term. It's clear that we don't need any reasoning here, since it's the same term on both sides:

$$ (x_j-y_j)\frac{v_j}{w_j}{w_j} $$


Let's look at the third term:

$$ \sum_{i=j+1}^{n} (x_i-y_i)\frac{v_i}{w_i}w_i  $$

Since the objects are sorted based on value density, we can say $ \frac{v_i}{w_i} \leq \frac{v_j}{w_j} $ for all $ j+1 \le i \leq n$.
We also know that $ x_i-y_i \leq 0$ for all $ j+1 \le i \leq n$ since $x_i = 0$  and $ 0 \leq y_i \leq 1$ for all $j+1 \leq i \leq n $.


Since that is the case and:

3. if $ a \leq b $ and $ c \leq 0 $ then $ ca \geq cb $

We can safely say that:

$$ \sum_{i=j+1}^{n} (x_i-y_i)\frac{v_i}{w_i}w_i   \geq \sum_{i=j+1}^{n} (x_i-y_i)\frac{v_j}{w_j}w_i  $$


So:


$$\sum_{i=1}^{n} (x_i-y_i)\frac{v_i}{w_i}w_i \geq \sum_{i=1}^{n} (x_i-y_i)\frac{v_j}{w_j}w_i $$

We can actually factor out the $\frac{v_j}{w_j}$ like so:


$$\sum_{i=1}^{n} (x_i-y_i)\frac{v_i}{w_i}w_i \geq \frac{v_j}{w_j}\sum_{i=1}^{n} (x_i-y_i)w_i $$ allowing us to immediately conclude the next line using the property $\sum_{i=1}^{n} (x_i-y_i)w_i \geq 0 $

$$\sum_{i=1}^{n} (x_i-y_i)\frac{v_i}{w_i}w_i \geq \frac{v_j}{w_j}\sum_{i=1}^{n} (x_i-y_i)w_i \geq 0 $$ which is the same as:

$$\sum_{i=1}^{n} (x_i-y_i)\frac{v_i}{w_i}w_i \geq 0 $$ which is the same as:


$$\sum_{i=1}^{n} (x_i-y_i)v_i \geq 0 $$



