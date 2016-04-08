Unlike Idle RPG, in Blolol RPG, you can create as many characters as you wish. However, only one of your characters can be active, and gaining XP, at once.

**Pro tip:** For convenience, all `characters:` commands can alternatively be prefixed with `chars:` and `c:`. For example:

```
<Raws> .rpg c:info
<Wheaties> Phreaky the Level 3 Thugblasta (582/6883 XP, 1 GS) played by R‌aws
(...)
```

### Creating a character

To create a character, simply:

```
.rpg characters:create <character name> <character class>
```

Where `<character name>` and `<character class>` can be anything you like. They can even contain spaces. Get creative! For example:

```
<Raws> .rpg characters:create Greg "Piss Wizard"
<Wheaties> Greg the Level 1 Piss Wizard has entered the game!
```

When you create a new character, it will automatically become your active character in the game.

### Listing your characters

To list all of your characters:

```
.rpg characters
```

Your characters will be listed, and your active character will be marked as such. For example:

```
<Raws> .rpg characters
<Wheaties> Raws's Characters
<Wheaties> 1. Greg the Level 5 Pissmancer (10147/14051 XP, 53 GS) (current)
<Wheaties> 2. Phreaky the Level 1 Thugblasta (5/2032 XP, 1 GS)
```

### Choosing your active character

To choose a different active character:

```
.rpg characters:choose <character name>
```

Where `<character name>` is the (case-insensitive) name of one of your characters. The character you choose will begin earning XP while you idle. For example:

```
<Raws> .rpg characters:choose phreaky
<Wheaties> Phreaky the Level 1 Thugblasta (5/2032 XP, 1 GS) has entered the game!

<Raws> .rpg characters
<Wheaties> Raws's Characters
<Wheaties> 1. Greg the Level 5 Pissmancer (10147/14051 XP, 53 GS)
<Wheaties> 2. Phreaky the Level 1 Thugblasta (5/2032 XP, 1 GS) (current)
```

### Listing all online characters

To list all online characters:

```
.rpg characters:online
```

This will show a list of every player's active character. For example:

```
<Raws> .rpg characters:online
<Wheaties> 2 Characters Online
<Wheaties> 1. Greg the Level 5 Pissmancer (10147/14051 XP, 53 GS) played by Raws
<Wheaties> 2. Rabies the Level 3 Trumplord (4439/10056 XP, 7 GS) played by Jep
```

### Showing details about a character

To show detailed information about your currently-active character:

```
.rpg characters:info
```

Or, to show detailed information about any character in the game:

```
.rpg characters:info <character name>
```

Where `<character name>` is the (case-insensitive) name of any character in the game. It can be yours or someone else's. For example:

```
<Raws> .rpg characters:info rabies
<Wheaties> Rabies the Level 3 Trumplord (4439/10056 XP, 7 GS) played by Jep
<Wheaties> Effects: Power of the Pastor (35% gear score bonus), Jep's Bane (-35% gear score penalty), Premium Subscriber (25% bonus XP earned while idling, granted by Premium Subscriber's Ring)
<Wheaties> Penalty: 3173 additional XP required to reach level 4
<Wheaties> Items: Shitty Old Sword (Weapon, Poor, Level 6), Premium Subscriber's Ring (Finger, Rare, Level 1)
<Wheaties> Leveling: About 1 hour since last level, about 19 hours until level 4
```

### Renaming a character

You can rename your characters for a 100% XP penalty. To do so:

```
.rpg characters:rename <old character name> <new character name>
```

Where `<old character name>` is the name of any of your characters, and `<new character name>` is the character's new name. The character will suffer a 100% XP penalty, which means that they will require 100% more XP to reach the next level.

### Changing a character's class

You can change your character's class for a 100% XP penalty. To do so:

```
.rpg characters:reclass <character name> <new character class>
```

Where `<character name>` is the name of any of your characters, and `<new character class>` is the character's new class. The character will suffer a 100% XP penalty, which means that they will require 100% more XP to reach the next level.

### Deleting a character

If you really want, you can delete a character:

```
.rpg characters:delete <character name>
```

Be very certain you want to do this!