# Grade's calculation

In order to generate a grade $G$ for each item, a grade $g_i$ is generated for each criteria of the item.

The sum of the grades is weighted with the number of criteria, noted $C$ and produces $G$, the final grade of the item.
$$
\displaystyle G = \displaystyle \frac{1}{C} \sum^C_{i=1}{g_i }
$$
Each grade is **between 0 and 1**. The nearer the grade is from 1, the higher the criteria or the item is close to the user request.

Here is an overview table of the possible comparisons between criterias, based on their type:

|      User's selection type      |      Item's selection type      |    Universe's selection type    |
| :-----------------------------: | :-----------------------------: | :-----------------------------: |
| Integer or floating-point range |    Integer or floating-point    | Integer or floating-point range |
| Integer or floating-point range | Integer or floating-point range | Integer or floating-point range |
|               Set               |               Set               |       Set with relations        |
|              Tree               |              Tree               |       Tree with relations       |

## User's selection: an integer or floating-point range

The user's selection is a range $[a;b]$, with $a$ the lower boundary and $b$ the upper boundary.

### Item's selection: an integer or floating-point (unique)

The item's selection is a unique numerical value, noted $x$.

#### Case n°1

$$
x \in [a;b]
$$

If $x$ is inside the user's range $[a;b]$, the grade is **1**.

#### Case n°2

$$
x \notin [a;b]
$$

If $x$ is outside the user's range $[a;b]$, the grade generated is degressive depending on the distance with the closest bound of the user's range.

#### Method

In order to generate the grade, we use the **normal distribution** or **Gaussian distribution**. More precisely, we use the **probability density function (PDF)**. The user's range $[a;b]$ is centered and reduced in order to represent the first standard derivation. The user's range is mapped on $[-2;2]$ for simplicity (arbitrary value).

The $x$ value is then centered and reduced and the grade generated is the value on the Gaussian curve.

*Remark* : if $x$ is inside the user's range $[a;b]$ (case n°1), the grade is automatically 1.

##### Formula

$$
\displaystyle pdf(x, \mu, \sigma) = \frac{1}{\sqrt{2 \pi \sigma^2}}\ e^{-\frac{(x-\mu)^2}{2 \sigma^2}}
$$

with 
$$
\mu = \frac{(a+b)}{2}
\\
\sigma = \frac{(b-a)}{2}
$$
So, centered and reduced,
$$
\displaystyle pdf(t) = \frac{1}{\sqrt{2 \pi}}\ e^{-\frac{1}{2}t^2}
$$
with 
$$
t = \frac{x - \mu}{\sigma}
$$
Assumed $pdf(t)$, the function providing the density of $t$ in a centered and reduced normal distribution.

Assumed $t$, the value of $x$, centered and reduced.
$$
grade = min(1, pdf(t)/pdf(2))
$$

###The item's selection: an integer or floating-point range

The item's selection is an integer or floating-point range, note $[x;y]$.

#### Case n°1

$$
[a; b] \subseteq [x; y]
$$

The item's range $[x;y]$ includes or is equal to the user's range $[a;b]$, the grade is **1**.

#### Case n°2

$$
[x;y] \cap [a;b] \ne \emptyset
$$

$$
or
$$

$$
[x;y] \cap [a;b] = \emptyset
$$

*Remark : we assumed this is not the case n°1.*

The item's range $[x;y]$ intersects or is disjoined from the user's range $[a;b]$.

- $[x;y]$ intersects $[a;b]$, the grade will be contained within the range $[0.25;1]$.
- $[x;y]$ is disjoined $[a;b]$, the grade will be contained within the range $[0;0.25]$.

#### Method

In order to generate the mark, we use the **normal distribution** or **Gaussian distribution**. More precisely, we use the **probability density function (PDF)**. The user's range $[a;b]$ is centered and reduced in order to represent the first standard derivation. The user's range is mapped on $[-2;2]$ for simplicity (arbitrary value).

##### $[x;y]$ intersect $[a;b]$

Assumed $[x', y']$, the item's range mapped in order to save the relationship on the user's range $[a;b]$.

Assumed 
$$
\displaystyle cdf(x) = \displaystyle\frac{1}{\sqrt{2 \pi}} \displaystyle\int_{-\infty}^x e^{-\frac{t^2}{2 }}\ dx
$$
Assumed *factor*, a factor that allows to normalize the grade in $[0.25;1]$ after the mapping of the user's range $[a;b]$ on $[-2;2]$. 

Here $factor = \frac{1}{(cdf(2) - cdf(-2))}$.

**The rating is done in 3 steps.**

1. First give the base grade, based on the integral of item's range, mapped on $[x':y']​$:
   $$
   grade = min(1, (cdf(y') - cdf(x'))* factor)
   $$

2. Second step apply a penalty for user's range parts not filled with the item's range. This step is applied twice (once for the upper part of the range, once for the lower part). She is applied only if necessary (*i.e.* the user's range is not filled). Only the step checking if the upper part is filled is shown below:
   $$
   grade = grade - min(cdf(-2), cdf(2) - cdf(y')) * factor
   $$

3. The last step normalize the result and bind it into $[0.25; 1]$ :

$$
grade = max(0.25, min(1, (grade * 0.75) + 0.25)) 
$$

##### $ [x;y]$ is disjoined from $[a;b]$ :

If the item's range does not intersect with the user range, the integral of the item's range is used as grade, mapped on $[0; 0.25]$.

## User's selection: a set of integer values

The user's selection is a set $U$ of integer values.

The item's criteria is a set $I$ of integer values.

The universe's criteria is a set of integer values with a relation graph $R$.

### Case n°1

$$
U \subseteq I
$$

The user's set $U$ is included or is equal, the grade is **1**.

### Case n°2

$$
I \subset U
$$

The item's set $I$ is included in the user's set $U$, the grade is proportionnal to the number of values selected by the user. Each value of the item is in fact included in the user's set.

#### Grade

$$
N = \frac{size(I)}{size(U)}
$$

### Case n°3

$$
I \cap U =  \emptyset
$$

$$
or
$$

$$
I \cap U \neq  \emptyset
$$

*Remark : we assumed this is not the case n°1 or n°2.*

The item's set $I$ intersects or is disjoined fron the user's set $U$, the grade is calculated with the relations $R$. 

##### Method

In order to generate the mark, we the **Floyd-Warshall**'s algorithm. It allows to compute the distance $d$ of the shortest path between two vertices of the graph and its diameter $D$.

More precisely, for each element of the user's set $U$, the distance $d$ towards each element of the item's set $I$. Each distance $d$ computed is weighted with the diameter $D$, to generate a relative value. This new weighted distance is noted $d'$. The average of the distances $d'$ is then computed.

*Remark* : $d$ can be infinite, if no path exists between two elements. $d'$ will be then negative.

##### Algorithme

$$
\forall~U_i \in U, \forall~I_j \in I
\\
d = floydWarshall(R, U_i,I_j)
\\
d' = max(0, \frac{D-d}{D})
\\
sumDistance = sumDistance + d'
$$



with 
$$
sumDistance = 0
\\
numberOfPaths = size(U) \times size(I)
$$
Assumed $floydWarshall(R, U_i, I_j)$, function computing the distance between $U_i$ and $I_j$ in the graph $R$.
$$
grade = \frac{sumDistance}{numberOfPaths}
$$

## User's selection: a tree

The user's selection is a tree. More precisely, we represent this tree as the set of his leaves, noted $U$.

The item's criteria is a set (of leaves), noted $I$.

The universe's criteria is a set (of leaves, from the *universe* tree) with a graph of relations, noted $R$.

We fall back in the last case, the user's selection is a set of integer values, and we use the same method.