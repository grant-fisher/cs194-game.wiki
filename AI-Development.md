### Inspirations
* Games
  - Zelda
    - Majora's Mask
    - Skyward Sword
    - Twilight Princess
  - Super Smash Bros.
    - Brawl
    - Melee
  - Celeste
* Movies
  - Matrix
* Other projects
  - [Realistic NPCs in Video Games Using Different AI Approaches](http://publications.lib.chalmers.se/records/fulltext/245348/245348.pdf)

### Brainstorming
* Elemental Control
  - Weather
  - Matrix

### Initial experiments

### Finite State Machine
* Development
* State transitions



NPC AI Structure

In order to provide realistic NPCs, they should ideally be able to respond to changes in the game state in a fluid and interesting manner. In addition, we want to make sure that it's actually fun to develop. So with that said, here's one thought for a possible AI structure

```
EnemyAI
  List<Action> inProgress  // the action's we're currently undertaking
  UpdateFn() // polled at each update step to determine actions
```

Each action is a coroutine which will be managed simultaneously. Depending on the world state we may wish to add new actions. Before adding, check whether the action is compatible with existing actions.
```
Action
  DoAction()
  IsCompatible(Action other)
```

Each NPC should also have a ``Decision`` mechanism used to switch between swappable actions. For example, if the NPC is running and has the option to jump, we need to decide whether to jump or continue running. This will be determined according to the NPC's priorities, and the current actions being compared. 
```
DecisionMechanism
  List<Priority> priorities // How much weight the AI assigns to each type of action (aggressive, survivalist, explorer, and so on)
  MakeDecision(Action current, Action other)
```

NPC development, therefore, will consist of defining the unit's priorities, the weights for each priority, and its available actions.

A sample enemy could look like this (rough structure)
```
Survivalist : NPC
  Actions = { run, jump, attack, crouch }
  Priorities = { /* aggro */ 0.1, /* survivalist */ 0.6, /* explorer */ 0.3 }

Run : Action 
{
   DoAction() { /* run coroutine */ }
   IsCompatible(Action other) 
   { 
     if other == crouch return true; 
     else return false;
   }
}
```
Example compatibility could be "run compatible with crouch and attack", "jump compatible with attack", "attack compatible with everything", "crouch compatible with run and attack". 

The decision mechanism would evaluate the consequences of switching between incompatible actions, and return a decision.