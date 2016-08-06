## Tasks
Tasks are in their most basic form a wrapper around various actions that a creep can perform. Each creep has a memory.taskList item which contains an array of tasks for the creep to perform. Each tick each creep works it sway thoguh its task list. 

## How are tasks called.
In the [main](https://github.com/Sriep/screeps/blob/master/main.js).function we call
```javascript
        raceBase.moveCreeps();
```
Now if we inspect [raceBase.moveCreeps()](https://github.com/Sriep/screeps/blob/master/race/race.base.js)
```javascript
    newMove: function () {
        for (var creepNaame in Game.creeps) {
            var creep = Game.creeps[creepNaame];
            tasks.doTasks(creep);
        }
    }
```
So we pass eadch creep to the [tasks.doTasks](https://github.com/Sriep/screeps/blob/master/task/tasks.js) method. This has a while loop which calls the doTask method of the task at the top of the creep's taskList array. So therefore:

** each task object consists of a constructor and a prototype.doTask method **



