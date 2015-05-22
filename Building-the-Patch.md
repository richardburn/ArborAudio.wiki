The heart of the patch is the Branch Production module.  This is where most of the process takes place and the abstraction is repeated multiple times to produce the overall tree.

The initial starting point required a single sine wave oscillator to produce a seed frequency.  This seed would then be taken and added to, by up to four more oscillators in each branch production patch.  Various ways of introducing randomness were implemented.  A simple _decide_ object gives a 50% chance of a frequency component being added to the input frequency. If selected, the branch produces a random multiplier for the additional frequencies.  The branches are combined with the seed to produce the complex branch tone.  There is also a 50% chance of a tremolo type effect being added. The default growth time is set at 4 seconds but this can be overridden by user input.

![branch production](https://cloud.githubusercontent.com/assets/11963116/7724885/6aed4918-feed-11e4-944c-4dc35339a113.png)

As more branches are added it is necessary to reduce the previous branch gain so that output gain is kept relatively uniform. A separate abstraction was built to carry out this function.  The amount of gain reduction may be set by the user within sensible extremes. The gain reducer also reduces the output to zero at the end of the tree's life, before resetting the parent branch oscillators to zero and lifting the gain to 0db in preparation for the next cycle. 

![gain reducer](https://cloud.githubusercontent.com/assets/11963116/7724889/6b0b1772-feed-11e4-8fac-16df679e5632.png)

The tree reset module takes the dying tree's frequency and reduces it to a lower frequency to seed the next tree.  This frequency is clipped to between 70 and 300hz to ensure the new seed is in a sensible range. The reduction factor (*0.0322) in this object took time to get right; too low and the new seed would always be 70 and too high resulted in the seed always set to 300.
 
![tree reset](https://cloud.githubusercontent.com/assets/11963116/7725279/fef9a3ec-fef0-11e4-8e9b-9d5e93a70d03.png)

The three modules described above are incorporated into the tree module. The number of iterations (levels of recursion) is not critical, however, eight branches seemed to give a pleasing result. The self contained tree module could then be incorporated into the larger structure that would deal with audio processing.

![tree structure](https://cloud.githubusercontent.com/assets/11963116/7724892/6b1707d0-feed-11e4-9f4d-add0e1d99525.png)

The main patcher connections are shown below:

![overview in edit](https://cloud.githubusercontent.com/assets/11963116/7724891/6b0d8f2a-feed-11e4-9569-1c4927224d35.png)

A random delay between tree start times, would introduce some interest and help listeners distinguish between separate tree objects. 
 
![delay](https://cloud.githubusercontent.com/assets/11963116/7724886/6b020786-feed-11e4-948d-7d4f8fbeadc2.png)

The panner sub-patcher places the tree in a random position within the stereo field. Visual confirmation is passed out to meters and a slider, although the slider can be moved, it does not change the pan parameters. (it might be better to disable the ability to move the slider in future versions).

![panner](https://cloud.githubusercontent.com/assets/11963116/7724890/6b0d7710-feed-11e4-8241-f91556285e6c.png)

The filter sub-patcher has a 50% chance of being routed into circuit and uses the SVF object to apply a low pass filter, with cutoff and resonance being generated in a random manner. The purpose of this filter is to reduce the high frequency content of the signal, while also reducing the output gain.  This gives the illusion of the sound being further from the listener and when combined with the panner, aims to place the tree in its own unique space.

![filter](https://cloud.githubusercontent.com/assets/11963116/7724887/6b09e06e-feed-11e4-91a2-f9d5589e0c8e.png)

