# Introduction

This post explores the drive to design chemical reactions that maximize the production of target molecules, drawn from the article:  

_Maximizing Output and Recognizing Autocatalysis in Chemical Reaction Networks is NP-Complete_  

by: Jakob L Andersen, Christoph Flamm, Daniel Merkle and Peter F Stadler  

[Look through it yourself here!](https://jsystchem.springeropen.com/track/pdf/10.1186/1759-2208-3-1)  

## About Chemical Reaction Networks  



Reaction networks are all of the possible chemical reactions that can occur between some given set of molecules. In this paper, this network is visualized as a [hyper graph](http://mathworld.wolfram.com/Hypergraph.html).  

To make a hyper graph out of chemical reactions a graph, **G (V, E)** is created like the one shown above. The set of vertices **V** represents the set of molecules, and every edge in **E** is a union between the reactant vertices and product vertices, taking the form _e = {{reacting molecules}, {produced molecules}}_.