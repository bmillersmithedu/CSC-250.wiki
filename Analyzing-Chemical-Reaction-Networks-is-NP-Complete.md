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

## What They Proved  

The paper addresses proves that finding one of four major pathways through a reaction network is NP-complete. Given a reaction network with _n_ nodes:  

1. there exists a pathway that maximizes flow from _any number of_ molecules to the desired output is strongly NP-complete  
2. there exists a pathway that maximizes flow from _exactly two_ molecules to the desired output is strongly NP-complete  
3. there exists a pathway that maximizes flow from _exactly one_ molecule to the desired output is NP-complete  
4. detecting autocatalytic reactions is NP-complete  

***

# Discussion  

