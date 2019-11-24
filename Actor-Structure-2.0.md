Hierarchy for our in-game people and animals. 

```
ActorBase
    ActorPlayer
    ActorNPC
       SpecificNPCType
```

``ActorNPC`` has AI and Priorities

All classes that inherit ``ActorBase`` utilize a StateMachine