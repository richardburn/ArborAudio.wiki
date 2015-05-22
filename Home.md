![overview](https://cloud.githubusercontent.com/assets/11963116/7724888/6b0a8366-feed-11e4-9444-4e17506f568b.png)

ArborAudio has been designed and built for the University of Wolverhampton MSc module on Music Computing. The module explores human perception and cognition of sound and how computers may be used in relation to these concepts.  

This patcher is based on generative systems such as fractals and in particular, the recursive nature of Lindenmayer systems which simulate organic growth. The sound generator represents the growth of 'audio trees', which start with a simple seed frequency and grow organically from that seed. The method of production ensures that each new branch is higher in frequency than the last, helping to establish the tree metaphor. The tree modules are all identical and are made up of a number of identical 'branch' structures.  This fits the L-system model in that, the same formula is applied over and over to produce the final result.  In this case, the end structure dies and is then re-seeded to produce the next structure. 

It is clear that no two real trees are identical and so, in order to provide variation to the sound, it was necessary make the system non-deterministic by introducing elements of randomness.  Stochastic processes were researched and applied in the construction of the various modules within the patcher. This has ensured that the tree metaphor is observed and that no two audio trees can ever be the same.

ArborAudio has been designed to be modular in construction, this allows for expansion of the system in many ways, for example, additional trees may be added, by simple replication of the Tree abstraction.  Similarly, additional branches could be added to the tree module in the same manner. 
