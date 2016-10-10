UIControl: button input from user
- onClick(), Attack -> Player.cs
- onClick(), Select Hero -> Player.cs
- - Updates UI Abilities based on hero selection


Player: Player movement and control of heros
- has knowledge of the selected hero
- Attack() -> Hero.cs (for the selected hero)
- Select(), updates selected hero
- Update(), movement input by mouse click -> Hero.cs (passes movement command to the selected hero)

Hero.cs: individual hero's actions. movement target and attack target. is abstract class which specific heros subclass
- Attack(), attacks the current target
- Move(), sets move position
- Update(), attempts to move to target movement position