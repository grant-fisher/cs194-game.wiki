### High level software design

We will use a proprietary state machine to handle behaviors for the player. At each update step, the player state will be evaluated (running, climbing, jumping, etc) and the state machine will be alerted if an update is needed.

Each state will be backed by a coroutine, which is a C# feature that allows for pausing at different points within a function. This is modeled after the player class used in Celeste.

Roughly, each state will have four methods implemented for it. For the Climb state, these would be 

ClimbBegin()
ClimbCoroutine()
ClimbUpdate()
ClimbEnd()


Begin and End transition into and out of the state. Update will be called at each Update() step according to Unity. The coroutine method is called after the update method, and should be for logic that we need to track the state of across multiple frames. For example, dashing needs a coroutine function, since we need to monitor dash behavior over a period of many frames.

Coroutines are wrapped by System.Action, because I couldn't figure out a different way to pass them to the StateMachine as callbacks. The other three are passed as UDelegateFn, which is a wrapper that I defined.

Animations will be handled using the Unity Animation/AnimationController assets. Each player will have an animation controller defined, which will be the same for all players. The motions (gif sprite animations) will be different for each player. Animation transitions will be defined by the state machine, so for example if the state switches from running to idling, then the animation controller will change the animation being played.

Checking for user input is done in Update(), which Unity calls at predetermined intervals.
All physics updates are done in FixedUpdate(), which Unity calls once per physics step. This seems to be the recommended paradigm, anyway.


### Defining characters

Enemies will be programmed with a pluggableAI interface with scriptable objects, to allow easy configuration of new behaviors, especially as these will not be as crucial to tune, and enabling rapid iteration is going to be more useful. See https://learn.unity.com/tutorial/5c515373edbc2a001fd5c79d for tutorial on scriptable objects. This is very similar to the state machine, but it makes it much easier to customize behaviors for different enemies.

### Defining the world

### Game implementation

Whatever works.

