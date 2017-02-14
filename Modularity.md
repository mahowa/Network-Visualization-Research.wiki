## Findings on Modularity -By Matt

### Initial Readings on Modularity
1) [Modularity and community structure in networks](https://drive.google.com/open?id=0B6sjjfAiYdbzS3o3NnFRWEtBMmM)

Notes: Block, Hierarchical clustering, community structure detection 

![Fig.1](http://imageshack.com/a/img924/6645/6AnmCB.png)

**Fig 1**. The vertices in many networks fall naturally into groups or communities, sets of vertices (shaded) within which there are many edges, with only a smaller number of edges between vertices of different groups.

**Detecting community structure in networks:** an optimization task in which one searches for the maximal value of the quantity known as modularity over possible divisions of a network. This problem can be rewritten in terms of the eigenvalues and eigenvectors of a matrix called the modularity matrix.

True community structure in a network corresponds to a statistically surprising arrangement of edges, can be quantified by using the measure known as _modularity_. One can search for community structure precisely by looking for the divisions of a network that have positive, and preferably large, values of the modularity

**Eigenvector ** or **Characteristic vector ** of a linear transformation is a non-zero vector whose direction does not change when that linear transformation is applied to it

![Matrix Example](https://upload.wikimedia.org/wikipedia/commons/0/06/Eigenvectors.gif)

[Eigenvalues and eigenvectors - Matrix examples](https://en.wikipedia.org/wiki/Eigenvalues_and_eigenvectors#Matrix_examples)



* n:= vertices

* Division of the network into two groups: 

* s_i:=1  if vertex i belongs to group 1 

* s_i:=-1 if vertex i belongs to group 2

* A_ij:= number of edges between vertices i and j  //values of adjacency matrix

* k_i\*k_j/2m:= the expected number of edges between vertices i and j if edges are placed at random

* **where k_i and k_j are the degrees of the vertices

* m=1/2 sum(i)k_i:= Total number of edges in the network.

* Modularity:= Q 

* Q:= The sum of A_ij  k_i*k_j/2m over all pairs of vertices i,j that fall in the same group.

### Modularity Equation
_Observing that the quantity 1/2(s_i\*s_j+1) is 1 if i and j are in the same group and 0 otherwise_
![Modularity Equation](http://imageshack.com/a/img923/7439/wqafzX.png)
_Equation 1_

Eq. 1 can conveniently be written in matrix form as

![Equation 2](http://imageshack.com/a/img924/867/k3AfKM.png)
_Equation 2_

s:= The column vector whose elements are the s_i and we have defined a real symmetric matrix B

**Matrix B**

![Equation B](http://imageshack.com/a/img923/6066/H0J818.png)

_Modularity Matrix_

s:=linear combination of the normalized eigenvectors u_i of B so that s =sum(i to n) a_i\*u_i with a_i  u_i ^T(Transposed) * S

![Equation 3](http://imageshack.com/a/img924/3420/TbQsCe.png)

where B_i is the eigenvalue of B corresponding to eigenvector u_i.

### Dividing Networks into More than Two Communities
_Additional contribution delta_Q to the modularity upon further dividing a group g of size n_g in two_
![Dividing Networks into More than Two Communities](http://imageshack.com/a/img922/6017/zBQHZh.png)

//TODO finish grabbing equations  // Ended bottom of page 4 



![Comparison of modularities for the network divisions  found by the algorithm](http://imageshack.com/a/img924/2880/nExtbA.png)
_Comparison of modularities for the network divisions found by the algorithm_

***


   **Related Works:** 
   http://www.pnas.org/content/103/23/8577?tab=related


[Finding and evaluating community structure in networks](http://journals.aps.org.ezproxy.lib.utah.edu/pre/pdf/10.1103/PhysRevE.69.026113)

Algorithms:

* Iterative removal of edges from the network to split it into communities, the edges removed being identified using any one of a number of possible ‘‘betweenness’’ measures, 
* These measures are, crucially, recalculated after each removal

[Community detection in complex networks using Extremal Opt imization](https://arxiv.org/pdf/cond-mat/0501368.pdf)
//TODO summarize

[Detecting the overlapping and hierarchical community structure in complex networks](https://arxiv.org/pdf/0802.1218.pdf)




***


2) [Modularity, Community Structure and, Spectral Properties of Networks](https://drive.google.com/open?id=0B6sjjfAiYdbzMndJQlhoVTZ4YzQ)

![Def. Modularity](http://imageshack.com/a/img922/4607/XRWBtJ.png)
_Modularity is the degree to which a system's components may be separated and recombined_


### Minimum Cut Partitioning
![Minimum Cut](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c0/Min_cut_example.svg/330px-Min_cut_example.svg.png)

_In graph theory, a minimum cut of a graph is a cut (a partition of the vertices of a graph into two disjoint subsets that are joined by at least one edge) that is minimal in some sense._ [Link](https://en.wikipedia.org/wiki/Minimum_cut)


### Calculating Modularity (AGAIN)

![Pij](http://imageshack.com/a/img921/3853/sJigxQ.png)

![Aij](http://imageshack.com/a/img922/5153/3XH8wG.png)

![Equation for modularity](http://imageshack.com/a/img922/8165/kURgXz.png)

![Linear Combination](http://imageshack.com/a/img924/7467/PbpNH9.png)

### Spectral properties of modularity matrix

● Vector (1, 1, 1, . . .) is always an eigenvector of B with eigenvalue zero

● Eigenvalues can be either positive or negative – So long as there is any positive eigenvalue we will never put all vertices in the same group

● But there may be no positive eigenvalues – All vertices in same group gives highest modularity – We call such networks indivisible

### Dividing into more than two groups

● Simplest approach is repeated division into two groups – Divide in two, then divide those parts in two, etc.

● Stop when there is no division that will increase the modularity – But this is precisely when the subgraph is indivisible – Stop when there are no positive eigenvalues of the modularity matrix




**Community centrality**: The magnitude of the vertex vectors measures how large a contribution they can make to the modularity.

**Core/Periphery Structure**: The angle that the vertex vectors make to the community vectors. (i.e., how close a vertex is to the middle of the group it belongs to)



***

# [Examples](https://github.com/mahowa/Network-Visualization-Research/wiki/Modularity-Examples)