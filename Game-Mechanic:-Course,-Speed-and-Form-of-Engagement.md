## Speed

The speed of your fleet is determined by your fleet composition.

All ships are rated a speed of `FAST`, with the sole exception of Battleship, which are rated `SLOW`.

Your fleet's speed depends on the majority of your ship. As in, if you have over half of your ship with rated speed of `SLOW`(namely, battleships), you will have a slow fleet. Otherwise, you will have a fast fleet.


## Course

The course of your fleet is determined by the way you place your ship.

If you place over half of your ship vertically, then your course is simply `VERTICAL`.

If you place over half of your ship horizontally, then your course is `HORIZONTAL`.

If you have an equal number of ships placed vertically and horizontally, your course will be decided *randomly*.


## Form of Engagement

The form of engagement is determined by the course of your fleet *and* the course of enemy fleet.

#### When both fleet have same course

Results in either `Parallel Engagement` or `Head-on Engagement`. Which one occurs are decided *randomly*.

#### When the two fleet have different course

Results in a scenario of [Crossing the T](https://en.wikipedia.org/wiki/Crossing_the_T). Which fleet is advantageous is then obvious.

Which fleet are crossed are determined by the speed of the fleet: The faster fleet will be the one who cross the enemy(`T-Advantage`) while the slower one will be the one being crossed(`T-Disadvantage`).
If both fleet have the same speed, which one is *crossed* will be decided *randomly*.

> *Psss: All of these are hidden parameters. You can't see them in the game UI, and you won't even know about it have you not read this page.*


To know why all these matters, checkout the page for [Combat Stages](https://github.com/tonY1883/fleet-battle/wiki/Combat-Stages)
