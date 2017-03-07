First round testing I used data set [Zachary's karate club](http://www-personal.umich.edu/%7Emejn/netdata/karate.zip) [Paper](http://www.jstor.org/stable/3629752?seq=1#page_scan_tab_contents)

This is the social network example on the modularity page 
![](https://camo.githubusercontent.com/bf64dfc15bc40c27f4bd88d157099831e2b6f85c/687474703a2f2f696d616765736861636b2e636f6d2f612f696d673932312f36362f45474d435a362e706e67)


Here is a picture of the original graph rendered using R in RStudio <br/>
![](https://preview.ibb.co/gwChdv/Original_Graph.png)


The fast community code is thoroughly documented, I intend to understand it then convert it to to take different file formats. I hope to make an easy conversion so the script will work nicely with formats for plotting points in r


Using R and RStudio I ran this code

    ## Load package
    library(igraph)

    xlist<-read.graph("C:\\Users\\jdbba\\OneDrive\\Documents\\School\\Research\\DataSets\\karate\\karate.gml", format="gml")
    plot(xlist)
    ##Cluster WalkTrap
    wtc <- cluster_walktrap(xlist)
    modularity(wtc)
    #modularity(xlist, membership(wtc))

    ##Cluster fast-greedy
    fc <- cluster_fast_greedy(xlist)
    modularity(fc)
    #modularity(xlist, membership(fc))

    ##Edge Betweenness
    eb <- cluster_edge_betweenness(xlist)
    modularity(eb)

    ##Cluster Spinglass
    cluster_spinglass(xlist, spins=2)
    cluster_spinglass(xlist, vertex=1)


With this as the output

	## Load package
	> library(igraph)
	> 
	> xlist<-read.graph("C:\\Users\\jdbba\\OneDrive\\Documents\\School\\Research\\DataSets\\karate\\karate.gml", format="gml")
	> plot(xlist)
	> ##Cluster WalkTrap
	> wtc <- cluster_walktrap(xlist)
	> modularity(wtc)
	[1] 0.3532216
	> #modularity(xlist, membership(wtc))
	> 
	> ##Cluster fast-greedy
	> fc <- cluster_fast_greedy(xlist)
	> modularity(fc)
	[1] 0.3806706
	> #modularity(xlist, membership(fc))
	> 
	> ##Edge Betweenness
	> eb <- cluster_edge_betweenness(xlist)
	> modularity(eb)
	[1] 0.4012985
	> 
	> ##Cluster Spinglass
	> cluster_spinglass(xlist, spins=2)
	IGRAPH clustering spinglass, groups: 2, mod: 0.37
	+ groups:
	  $`1`
	   [1]  9 15 16 19 21 23 24 25 26 27 28 29 30 31 32 33 34
	  
	  $`2`
	   [1]  1  2  3  4  5  6  7  8 10 11 12 13 14 17 18 20 22
	  
	> cluster_spinglass(xlist, vertex=1)
	$community
	 [1]  1  2  3  4  5  6  7  8 11 12 13 14 18 20 22 17 10

	$cohesion
	[1] 14.5

	$adhesion
	[1] -29

	$inner.links
	[1] 34

	$outer.links
	[1] 10





TODO: 

Look into Fast Community Detection Algorithm with GPUs <br/>
What do these results mean <br/>
Need the output of the modularity graph