After placing the ships, the game enters the Combat stage, which itself can be divided into multiple stages.

## Aerial Combat

With the superior range of their aircraft, aircraft carriers can engage their enemies way before the main fleet, launching preemptive strike when their opponents are unable to retaliate.

The *Aerial Combat* stage is triggered if the fleet composition of either side contains at least one aircraft carrier.

At this stage, player is provided with two chance of attack for every aircraft carrier in their fleet. Player with no aircraft carrier in their fleet will not be able to act at all.

Which side attack first is decided randomly.

Notice that if both side have no aircraft carrier, this stage will not be triggered and the game will proceed into Combat Stage directly.

## Combat Stage

In this stage , the player will act in turns to attack the enemy fleet, similar to the classic *Battleship*. Player can freely choose a coordinate on the enemy's map to attack.

But here, your chance of action is largely tied to the ships you have.

### Order of action

The order of action is determined by the classes of the ships. As the two fleet approach each other, the ships will attack in the following order, based on the range of their armament:

`Battleships` → `Cruisers` → `Destroyers` → `Aircraft Carriers`

Notice that if you do not have a particular class of ship, you'll have to wait for the enemy's ship of that class finish their action before you will be able to act, during which you will not be bale to act at all.

After the fleet get close with each other(which is , after the first round), they will act in tandem turn, just like in the traditional *Battleship*, unless they are sunk. 
A sunken ship will not be able to act at all (Obviously), and its turn will be skipped.

### Number of attacks

The number of attack available each turn is determined by the class of ship acting in this turn and the current [form of engagement](https://github.com/tonY1883/fleet-battle/wiki/).

Here is a brief table about the number of attack each turn for different ship classes, under different form of engagement.

| No. of attacks    | Parallel | Head-on | T-Advantage | T-Disadvantage |
|-------------------|----------|---------|-------------|----------------|
| Aircraft Carriers |     1    |    1    |      1      |        1       |
| Battleships       |     2    |    1    |      2      |        1       |
| Cruisers          |     1    |    1    |      1      |        0       |
| Destroyers        |     1    |    1    |      1      |        0       |

Notice that aircraft carriers are not affected by the form of engagement: they provide 1 attack in their turn no matter what the form is.


But how to sunk a ship with all these attacks? See the page for [Damage Calculations](https://github.com/tonY1883/fleet-battle/wiki/Game-Mechanic:-Damage-Calculation-and-Victory-Condition)
