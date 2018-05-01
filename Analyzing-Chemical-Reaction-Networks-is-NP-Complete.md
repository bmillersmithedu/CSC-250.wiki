# Introduction

This post explores the drive to design chemical reactions that maximize the production of target molecules, drawn from the article:  

_Maximizing Output and Recognizing Autocatalysis in Chemical Reaction Networks is NP-Complete_  

by: Jakob L Andersen, Christoph Flamm, Daniel Merkle and Peter F Stadler  

[Look through it yourself here!](https://jsystchem.springeropen.com/track/pdf/10.1186/1759-2208-3-1)  

## About Chemical Reaction Networks  

![Graph](https://mail-attachment.googleusercontent.com/attachment/u/0/?ui=2&ik=04db0e1526&view=att&th=1631c135ada26f17&attid=0.1&disp=safe&realattid=ii_jgnrf1uw0_1631c1337202f7f0&zw&saddbat=ANGjdJ8nDuwvaJlkW1_0LDPOi1cEBWDbhNL9umUUt13NrJ8Mva49gDojA6tM7PYuXJeYTZIwFM78b-lZ6_mbxae7yIZAEvow2e-myXJNqZx7WwvYuO2kn94lik3OruvDKE7EN7-iY_njE2e2sATpLslMLb7AzbmVFoselgnJr6QsxLzn5KmCJJY32FNr-aHANyHj-YSmXIRKCccJJJ3CNdE1N4jZsJbBGixXSiJbw6PbBWB4Hdburpd0gsNIDJIFThkjw_w2iw0Q3UlXvrgfY_wAvLdpAlzn1I1nj9TM9rzX2ZcX9KPzgKbDrEHxhhqgeMARdZRyglU3Sp7_Z7jRVMh85MnyFUgxtqq27X89Gg5KzTLSN7ma16K1ASSuv-0HAWYlubfC4Jl6lL4j3r2bobmnH40QcXx5qe0Hy3jr4fO1EseSomByQRydKiW0ywF6-mRFXXjCYMdRQpBokC150oOjg2cRc2M_0fe1LqKgRxh57sTOckqBtqV3cFfqyCamk-IXn9xTuQa6V-j1kiK8SwXpsM4Akio9ToKapjirY_c5kgImzEi7YHMkoASeS-VUoBfEzr3h2F5pSTZt1L33XbzilyOcUwuLOhfmroBHtho0FVVkhlBoPBcbu5cnuDw)

Reaction networks are all of the possible chemical reactions that can occur between some given set of molecules. In this paper, this network is visualized as a [hyper graph](http://mathworld.wolfram.com/Hypergraph.html).  

To make a hyper graph out of chemical reactions a graph, **G (V, E)** is created like the one shown above. The set of vertices **V** represents the set of molecules, and every edge in **E** is a union between the reactant vertices and product vertices, taking the form:  

_e = {{reacting molecules}, {produced molecules}}_  

