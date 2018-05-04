# Introduction

This post explores the drive to design chemical reactions that maximize the production of target molecules, an important goal to chemists in all disciplines. Maximization of output provides more efficient methods of synthesis by channeling as much input into the desired output, avoiding often dangerous side-products. The proof that finding such pathways in these networks NP-complete is addressed in this article:  

_Maximizing Output and Recognizing Autocatalysis in Chemical Reaction Networks is NP-Complete_  

by: Jakob L Andersen, Christoph Flamm, Daniel Merkle and Peter F Stadler  

[Look through it yourself here!](https://jsystchem.springeropen.com/track/pdf/10.1186/1759-2208-3-1)  

Another part of this paper refers to [autocatalytic](https://en.wikipedia.org/wiki/Autocatalysis) reactions. These reactions produce at least one molecule that was also required in the reaction, which can look like:  

A + B -> 2B  

***


## About Chemical Reaction Networks  

![Graph](http://i64.tinypic.com/m9ro7a.png)

[Chemical reaction networks](https://en.wikipedia.org/wiki/Chemical_reaction_network_theory) are models of possible chemical interactions that can occur between some given set of molecules. In this paper, this network is visualized as a [hypergraph](http://mathworld.wolfram.com/Hypergraph.html).  

The main graph, **G (V, E)** is created like the one shown above. The set of vertices **V** represents the set of molecules, and every edge in **E** is a union between the reactant vertices and product vertices, taking the form:  

_e = {{reacting molecules}, {produced molecules}}_  

***

## What They Proved  

The paper addresses proves that finding one of four major pathways through a reaction network is NP-complete. Given a reaction network with _n_ nodes:  

1. there exists a pathway that maximizes flow from _any number of_ molecules to the desired output is strongly NP-complete  
2. there exists a pathway that maximizes flow from _exactly two_ molecules to the desired output is strongly NP-complete  
3. there exists a pathway that maximizes flow from _exactly one_ molecule to the desired output is NP-complete  
4. detecting autocatalytic reactions is NP-complete  

***

# Discussion  

Overall, I think this is a really cool concept. Being a Chemistry major at Smith College I am fairly familiar with most forms of reactions, but I had never thought of arranging them in this way. Studying reactions from within chemistry itself generally takes a qualitative angle (for instance, how do I get from compound A to B?) as opposed to quantitatively (how can I maximize production so I only make product B?).  

***

## Difficulties with the Proof

One part of the proof that still does not makes sense to me is the roll of [Flux Balance Analysis](https://en.wikipedia.org/wiki/Flux_balance_analysis#Simulations) in the proof. It is mentioned in the introduction and the terms _influx_ and _outflux_ are frequently used in the proof, but I don't quite understand whether this refers to mass, molecules, or energy.

Another problem I had was understanding the proof for "there exists a pathway that maximizes flow from _exactly two_ molecules to the desired output is strongly NP-complete". This problem was described as having only one input, but the "bi-molecular reactions" referred to in the paper were not limited to only one type of molecule. I am not sure whether they are referring to reactions between one type of molecule, or one molecule from an input node Q and another from a corresponding non-input node Z (see pg 4-5 of [the proof](https://jsystchem.springeropen.com/track/pdf/10.1186/1759-2208-3-1) for reference).  

***

## Areas for Improvement  

This proof is assuming perfect reactions in perfect conditions. Unfortunately, chemistry does usually follow ideal conditions. Chemical reactions are actually very particular, and if molecules never get around to colliding, the reaction will not happen. This paper does not take into account such impurities.  

Also, these chemical reaction networks operate on the assumption that every possible product of a reaction is known and characterized. If this were the case, then chemists would not have numerous journals through which they share the new reactions and new molecules they discovered in lab. [Journals like this one](https://pubs.acs.org/journal/joceah).  

***

# Conclusion  

Proving that finding optimal paths through chemical reaction networks is NP-complete means that they are very difficult problems to solve. Exact algorithms cannot be used to find these paths efficiently within such complicated networks, so a more generalized approach is necessary. This means that approximate algorithms will need to be developed on a case-by-case basis. 

## What Does This Mean For Chemistry?  

As the field of [Systems Chemistry](https://en.wikipedia.org/wiki/Systems_chemistry) grows, so does the need for  approximate-analysis techniques. It is important to analyze chemical reaction networks in order to minimize the number of experiments run in order to obtain the "best result possible", but this is a daunting task for the seemingly simplest networks currently. 

### Learn More About This Area of Study!

1. [Lecture series courtesy of Ohio State University](https://crnt.osu.edu/LecturesOnReactionNetworks)  
2. [The math behind the models](https://reaction-networks.net/wiki/Mathematics_of_Reaction_Networks)  
3. [Computing Polynomials](https://pubs.acs.org/doi/abs/10.1021/acssynbio.5b00163)