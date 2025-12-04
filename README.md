
# Group Dubi Dubi Dap Dap (Java OOP Project)

## 1.) Project Title
**Honkai: Star Rail – Poor Trailblazer Edition**

## 2.) Description / Overview
This project is a simple turn-based RPG battle simulator directly based on a popular gacha game "Honkai: Star Rail" by Hoyoverse. 
 
The game demonstrates core Object-Oriented Programming (OOP) concepts through a working battle system featuring characters, enemies, waves, skills, and SP management. The system allows easy modification of enemies and team composition.  

This project primarily serves as a way to showcase some of the fun things we can do inside java. 

## 3.) OOP Concepts Applied

### **Encapsulation**
Character and Enemy stats (HP, ATK, DEF, etc.) are stored as private fields. They can only be accessed and changed by using getters and setters.
```
//Attributes
private final String name, element;
private int maxhp, hp, atk, spd;

//Getters
public String getName(){ 
    return name;
}
public int getHP(){ 
    return hp; 
}
public int getAttack(){ 
    return atk; 
}

//Setters
public void setShielded(){
    this.shielded = true;
}
```

### **Inheritance**
All characters inherit from a base class:
```
public class Trailblazer extends Character
public class DanHeng extends Character
public class March7th extends Character
public class Natasha extends Character
```
Likewise, all enemies inherit from:
```
public class Enemy
```
This reduces repeated code and allows new characters or enemies to be added easily.

### **Polymorphism**
The same method call behaves differently depending on the object:
```
public abstract void skill(Enemy target, SP sp, Character[] team, Enemy[] enemies);
public abstract void ultimate(Enemy target, SP sp, Character[] team, Enemy[] enemies);
```

### **Abstraction**
The program hides complex logic behind simple method calls.
```
takeDamage(int dmg);
basicAttack(Enemy target, SP sp);
heal(int amount);
```

## 4.) Program Structure
| Class                                           | Description                                                                                     |
| ----------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `Game`                                          | Runs the entire game. Handles waves, SP, and calling battle logic.                              |
| `Character`                                     | Abstract parent class for all playable characters. Contains HP, ATK, methods, and shared logic. |
| `Trailblazer`, `DanHeng`, `March7th`, `Natasha` | Player subclasses with unique attack and skill behaviors.                                       |
| `Enemy`                                         | Abstract parent class for all enemies. Contains HP, ATK, methods, and shared logic.                                                                     |
| `SilvSoldier`, `SilvCannoneer`, `SilvLieutenant`                                  | Standard enemies with each unique skills.                                                                                 |
| `Lordly Trashcan`                      | Final boss of the Game.                                                |
| `SP`                                            | Manages Skill Points used by characters.

## 5.) How to Run the Program
If you are using any Java IDE: Inside the folder `Java`. Open the file named `Game.java` and run the program. Make sure all files are within the same folder.

`Java` folder should contain:
- `Character.java`
- `DanHeng.java`
- `Enemy.java`
- `Game.java`
- `LordlyTrashcan.java`
- `March7th.java`
- `Natasha.java`
- `SilvCanonneer.java`
- `SilvLieutenant.java`
- `SilvSoldier.java`
- `SP.java`
- `Trailblazer.java`

Ignore `.class` files.


## 6.) Sample Output
<p align="center">
  <img src="SampleOutput/sample_output_1.png" width="400"><br>
  <i>Figure 1: Start and Main Screen</i>
</p>

<p align="center">
  <img src="SampleOutput/sample_output_2.png" width="400"><br>
  <i>Figure 2: Choosing an ally to shield</i>
</p>

<p align="center">
  <img src="SampleOutput/sample_output_3.png" width="400"><br>
  <i>Figure 3: Enemy Attacking</i>
</p>

## 7.) Author and Acknowledgement
**Authors**:\
Javier, Ferdinand Matthew A.\
Pontigon, John Russell C.\
Triviño, Nicko A.

**Acknowledgements**:
- Honkai: Star Rail for project inspiration.
- Ma'am Christiana Grace Alib for being a considerate and kind professor.
- Friends and Family for their support.

## 8.) Other Sections
**Future Enhancements:**
- Add visual effects
- Improve gameplay flow
- Add more Characters
- Add more Enemies
- Add more Mechanics
- Add working character passives
- New Bossess
- Improve code structure

**References:**
- Honkai: Star Rail (Game Mechanics Inspiration)
- Java OOP Lesson Materials
- Java OOP Online Tutorials
