Implement **path finding** for npcs?

and/or

**decision trees**, for example: in a duel npc can decide should they shoot, reload, run, take cover, etc. <br>

![image](https://github.com/user-attachments/assets/5f5d5229-4cc2-4950-a923-d8d506e37116)

A keyword is **state**

What elements are part of the current state? <br>
* How much ammo they have
* HP
* can they see the enemy? -- if hp is high, and ammo is high, seek out enemy; else, if ammo is low, reload.
* 

So at an interval the state is checked and a decision is made.<br>

Also maybe **dialogue trees**
