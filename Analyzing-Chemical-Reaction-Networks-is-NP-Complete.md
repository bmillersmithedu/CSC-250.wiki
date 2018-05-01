# Introduction

This post explores the drive to design chemical reactions that maximize the production of target molecules, an important goal to chemists in all disciplines. Maximization of output provides more efficient methods of synthesis by channeling as much input into the desired output, avoiding often dangerous side-products. The proof that finding such pathways in these networks NP-complete is addressed in this article:  

_Maximizing Output and Recognizing Autocatalysis in Chemical Reaction Networks is NP-Complete_  

by: Jakob L Andersen, Christoph Flamm, Daniel Merkle and Peter F Stadler  

[Look through it yourself here!](https://jsystchem.springeropen.com/track/pdf/10.1186/1759-2208-3-1)  

## About Chemical Reaction Networks  

![Graph](https://gm1.ggpht.com/9dBTgpgo-Pr6prvE6PHci8Rv1MsytQ-4_QABUWu-p9iY1CnXV98giFvqW9Qa6bhqUet3i7nwWpPYDXmACmzU_TjnKHvxABenqzKNKWTpTSNMKoe_brksw6ys7F6D9MM55fmHkDhE42xkkh3aAljL9GrS7gFlIRM8R3hcNMtCon2fKF1FXGQRxC9Ak6nDi2fXEvoxQWKldN8-k0z3STCEzi9RweQBY3AlnqF_EOYeF6QV6SG23l-_mwBwoJ4eIqxk0mqJUP0lLLrvk2sr6w51ChAddSn2AYt-_e9oUXrWc9fSrrq4i4vAFSWixWudd842NmBAXmiI9SrDPAFxU8G_91q_v38mo8_tY-bJzqzanM2jAicmB6DRogqIcQ0zBcSRlh16JzTcO6VeYo7pHUvDK8Eldn_6A-0-vbxCSK-BaBZ1AU1DJmKl2r5lRziY7LWvLbeTuxDfn8gIx9a1RwouospBJNyOCqPVmi5TKZndisBUpf2wo9Sq6UPfIwrz8M7nFC5tOVwHYwTSfVR8lowQn0AVimdzynWu5Uwi5W7KOH7YkrlCenY-h1FcJcRmL_90vjCeqNg4FYBzpILupQovo_RxFqhdhoTBH_SyC58oBOQzThoMdqgwndzhUM57qyYEjWzGaOnn7X3DjjrAUA6sseDNwLlqQoo7AZ28VA8L4i7Zq4R5tHFhEilU6vk=w966-h650-l75-ft)

[Chemical reaction networks](https://en.wikipedia.org/wiki/Chemical_reaction_network_theory) are models of possible chemical interactions that can occur between some given set of molecules. In this paper, this network is visualized as a [hypergraph](http://mathworld.wolfram.com/Hypergraph.html).  

The main graph, **G (V, E)** is created like the one shown above. The set of vertices **V** represents the set of molecules, and every edge in **E** is a union between the reactant vertices and product vertices, taking the form:  

_e = {{reacting molecules}, {produced molecules}}_  

## What They Proved  

The paper addresses three major pathways through the reaction network. Given a reaction network with _n_ nodes:  

1. there exists a pathway that maximizes flow from any combination of inputs to desired output  
2. there exists a pathway that maximizes flow from two molecules 