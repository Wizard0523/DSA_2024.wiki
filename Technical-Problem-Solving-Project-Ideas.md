### Project Requirements:
* database with 10,000 entries
* 2 data structures
* 2 algorithms

### Implement **path finding** for npcs? <br>
https://www.youtube.com/watch?v=NTTTjQDfmyA <br>
I could use the A* algorithm to program a junkyard dog to navigate around a junkyard maze. <br>
Also when it sees the players it chases them, until it loses line of sight.<br>

![6sf5em2xlm_29c23obyhm_anim0783](https://github.com/user-attachments/assets/c518286d-4652-418f-b9ac-63e91d56d605)


and/or

### **decision trees**, for example: in a duel npc can decide should they shoot, reload, run, take cover, etc. <br>

![image](https://github.com/user-attachments/assets/5f5d5229-4cc2-4950-a923-d8d506e37116)

A keyword is **state**

What elements are part of the current state? <br>
* How much ammo they have
* HP
* can they see the enemy? -- if hp is high, and ammo is high, seek out enemy; else, if ammo is low, reload.
* 

So at an interval the state is checked and a decision is made.<br>

### Also maybe **dialogue trees**
