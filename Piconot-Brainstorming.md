Maybe get rid of states in favor of "current direction" 
Allow user to choose between 
Go until, more control flow
If we keep states, let them have names

$$i^{th}$$

Do we want to limit solutions of what is easy to just the empty room and maze and make other things difficult 

More convential programming language constructs (like if statements?)

currently declarative, is there a way to make it functional?

allows users to define a subroutine (i.e. do a vertical sweep loop)

states are like trees, rules for a state grouped together

We want to mantain:

user defined states

checking for walls

movement connditional on the above

---

Names for language:

picothoughts

piconaught

picoplot

---

We want to replace NEWS / xxxx / **** with specifying walls and blanks (with directions)  anything else is assumed to be *s

We don't like having to remember if N*** is a north wall or a north blank.  Also having an x in the middle is annoying since it means determining if it is east or west.

We like allowing function calls were the subroutines of a function are more than just f_1, f_2, ..., f_n.

We like trees, with curly braces.

GoUntil, same implementation but syntax hides the check at each step.

---

Sample Code
```
faceN { #hand on East
  N! -> faceW #turn left
  E if E_ -> faceE #turn right
  E! N_ -> N #keep going
}
```
Also Renata and Michael's ITR syntax:
`s0 < >v^! <_ -> s1`

Concerns for when we catch errors:
| Runtime | Compile |
| Crash (into a wall) Rule (e.g. `WE! -> E`) | "Already handled by rule X" |
| Invalid movement (change?) | Self conflicting (e.g. `WE! E_`) |
Does incorporating direction for user use mean new functionality?