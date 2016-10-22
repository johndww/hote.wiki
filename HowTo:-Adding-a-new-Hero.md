HOW TO ADD A NEW HERO:

1. Visual Studio: add a row in the Hero file, on the HeroType enum for your new hero
2. Visual Studio: duplicate the script EarthMage. change obvious wording to your new hero.
3. UIControl script -  add the ui public var similar to     public GameObject earthMageAbilityUi; next to the TODO,     // TODO add the rest of the characters
4. UIControl script -    add the heroType mapping similar to         map.Add(HeroType.EarthMage, this.earthMageAbilityUi); next to the TODO,         //TODO add other abilities by type
5. Unity: add the new UI abilities for your hero to the overall canvas by duplicating the EarthMage. disabled. abilitity onClick can be left unchanged
6. Unity: update UIControlScript public var to link your new Hero Abilities UI
7. Add the portrait image of the player in the UI

optional if you want your hero to start as one of the 4 starting chars, open the Player game object in Unity Hierarchy and in the public array variable, Character Prefabs, set the 4 you want to use.