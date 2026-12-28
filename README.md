# Joint avoidance over countable fibres and partition dimension

Siyuan Li

Read the [paper](main.pdf) or the [LaTeX source](main.tex).

Let $q:X\to Y$ be a continuous map on a nonempty compact metric
space of dimension $n<\infty$, with Hausdorff target and at most countably many
points in each fibre. For a generic continuous real function $w$
on $X$, its zero set $D$ satisfies

$$
\dim\{y\in q(X): \#(D\cap q^{-1}(y))\ge k\}\le n-k
\qquad(1\le k\le n+1).
$$

In particular, $\dim q(D)\le n-1$ and no fibre contains more
than $n$ zeros. This yields a base of open sets whose boundary
images have dimension at most $n-1$.

We also show that a closed continuous map of uniformly bounded
finite multiplicity on a normal Hausdorff space has partition
dimension equal to the dimension of its domain. This covers
noncompact metric spaces. The paper gives affirmative answers to
[Krzempek's Questions 8.3 and 8.4](https://www.academia.edu/30636442/Another_approach_to_dimension_of_maps)
and includes the bounded finite multiplicity case of Question 8.2.

## The common argument

Section 2 proves a general position theorem for independently
chosen scalar functions of different coordinates. Each coordinate
must determine the value of a common map with countable fibres,
and the coordinates must jointly distinguish points. A bound on
the sizes of the individual coordinate fibres alone is insufficient.
Section 3 uses this theorem on tuples of points in a single fibre.

## An application to Borsuk covers

Section 4 gives sufficient conditions to extend a multiple cover
by compact sets of diameter less than one across an open set
containing no unit pair. The old classes may change. In four
dimensions the only tuples that require a common map are pairs of
distinct neighbours of one point. Section 5 exhibits a fixed open
set where the required low-dimensional Lipschitz parametrisations
of pairs and triples fail. The example itself admits a two-set
cover. The general four-dimensional Borsuk problem remains open.

## Reading and verification

The proofs use no numerical certificates. The PDF can be rebuilt
with Tectonic or a standard LaTeX installation. With pdfLaTeX,
compile twice to resolve references. The checksums in
[SHA256SUMS](SHA256SUMS) identify the distributed files.

Siyuan Li organised the research and set the goals and acceptance
criteria. OpenAI Codex with GPT models developed the proofs,
wrote the manuscript and conducted the internal reviews.
There has been no independent human verification.
We make no priority claim.
