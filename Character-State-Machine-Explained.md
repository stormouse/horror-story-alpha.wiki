# Character State Machine

## API
#### Perform Action
To perform action in a state-safe way, use NetworkCharacter's Perform method.
If you call an action function that is not valid at the time, the character will do nothing, hence safety.
```
/* function signature:
 * Perform(string action, GameObject sender, ActionArguments args) 
 */
character.Perform("Attack", this.gameObject, null);
```

#### Register Action
To add a valid action under certain state, use Register method.
```
/* function signature:
 * Register(CharacterState state, string action, ActionFunction method)
 */
character.Register(CharacterState.Normal, "Deploy", MyDeployMethod);

// character.Unregister(CharacterState.Normal, "Deploy"); -> remove the action like this, not very useful.
```

#### Transit (Dangerous)
To force the state machine to transit from outside the class, use Transit method. This method is usually used if you want to customize the state machine (e.g. adding a skill).


<u>No protection on whether the transition is valid</u>. (Like from Dead to Stunned is not valid but you can do this)

Remember the method terminates whatever the character is currently doing. Think about all the previous state/status your character could be in, do state check yourself, and remember to retransit to 'Normal' states (usually) after your work is done.

If you want to terminate a cast animation, use <u>Perform("EndCasting", ...)</u> instead of Transit(CharacterState.Normal);

```
// signature: Transit(CharacterState nextState)
Transit(CharacterState.Stunned);
```

#### Switch Coroutine (Dangerous)
To add some delay/animation/tween, code your coroutine and use SwitchCoroutine to make it happen.

<u>No protection for previous coroutine that the character is working on</u>. It will be instantly stopped and discarded.

```
// signature: SwitchCoroutine(Coroutine newCoroutine)
Coroutine c = StartCoroutine(PlayShowOffAnimation(2.0f));
SwitchCoroutine(c);
```


## Built-in Functions and Transitions

#### Valid Actions

By default, these actions under certain states are valid.

- CharacterState.Normal {Attack, Stun, Die, StopMovement}
- CharacterState.Stunned {Wake, Stun, Die}
- CharacterState.Casting {EndCasting, Stun, Die}

StopMovement is helper function setting a character velocity to zero

#### State Transitions
- Attack will change the state to 'Casting'
- Stun will change the state to 'Stunned'
- Wake will change the state to 'Normal'
- EndCasting will change the state to 'Normal', if not stunned or killed while casting

Rule: Any attack/skillcast/deploy should put the character state to 'Casting' (and check if the transition is valid yourself), then <u>use Perform('EndCasting',..)</u> to safely recover character state after your animation or something finishes.


## Elements
#### CharacterState
- Wait: While players are waiting for the game to start, don't use it
- Normal: Character can move, attack, use abilities or gadgets (if already cooled down, and you're supposed to control your own cooldown outside). Also can get hit, damaged, killed.
- Stunned: Character cannot move/attack/use abilities, but still can be damaged or killed
- Dead: Character is already dead.

#### ActionArguments
Currently there are 2 useful subclasses of action arguments. Pass them as ActionArguments and simple cast them back in the action functions.
```
class StunArguments : ActionArguments { float time; } // duration of stunning
class MoveArguments : ActionArguments { float h, v; } // horizontal & vertical input from player or AI controller
```


#### Coroutine
Coroutine is like a tiny thread but it's not really multithread so you'd consider no safety issues. Common usage of coroutines includes delaying function call, play animation, create tweens (like when the hunter's hook grabs people) etc.

Our character only have one slot for coroutine: currentCoroutine. It works as a state-related timer. That is how we implement 'Stun'.



## Structure

#### Delegate
Action functions are a group of functions that receives sender game object and (sometimes) extra arguments for some actions. This is what you will bind to the state machine.

```
Delegate void ActionFunction(GameObject sender, ActionArguments args);
```

#### State-Action Dictionary
The state-action dictionary is the core of our state machine. Only actions that are valid to certain state are added to the dictionary under the corresponding state key.
```
actions : Dictionary<CharacterState, Dictionary<string, ActionFunction>
```


***

## Sample Code

#### Hook Ability from HunterSkills.cs

```
    /* --------- Setup Hook Ability -------- */ 
    character.Register(CharacterState.Normal, "Hook", HookMethod);
    

    /* ----------- Use Ability -------------*/
    if (Input.GetKeyDown(KeyCode.Space))
    {
        character.Perform("Hook", gameObject, null);
    }
```

```
    /* ---------- Implementations --------- */
    /* Hook action that will be bound to state machine */
    void HookMethod(GameObject sender, ActionArgument args)
    {
        if (!hasHook)
        {
            return;
        }
        Ray mouseRay = Camera.main.ScreenPointToRay(Input.mousePosition);
        RaycastHit info;
        if (Physics.Raycast(mouseRay, out info))
        {
            Vector3 dest = Vector3.Scale(info.point, new Vector3(1, 0, 1));
            Vector3 origin = Vector3.Scale(transform.position, new Vector3(1, 0, 1));
            Vector3 dir = dest - origin;
            CmdHook(dir.normalized);
        }
    }

    /* Invoke on server */
    [Command]
    void CmdHook(Vector3 dir)
    {
        if (!hasHook)
        {
            return;
        }
        _HookMethodServer(dir);
        _HookMethod(dir);
        RpcHook(dir);
    }

    /* Invoke in all the clients */
    [ClientRpc]
    void RpcHook(Vector3 dir)
    {
        _HookMethod(dir);
    }

    /* Server-only logic */
    void _HookMethodServer(Vector3 dir)
    {
        character.SwitchCoroutine(StartCoroutine(_ThrowHookDelay(dir, 0.4f)));
    }

    /* Delay function call to sync with animation */
    IEnumerator _ThrowHookDelay(Vector3 dir, float delay)
    {
        yield return new WaitForSeconds(delay);
        hook = Instantiate(hookPrefab, transform.position + mDiff * dir, Quaternion.LookRotation(dir));
        var hc = hook.GetComponent<HookControl>();
        hc.hunter = gameObject;
        hc.hookSpeed = hookSpeed;
        hc.hookRange = hookRange;
        hc.Throw();
        // Spawn objects with NetworkServer!
        NetworkServer.Spawn(hook);
    }

    /* Client-side implementation of Hook function */
    void _HookMethod(Vector3 dir)
    {
        // stop hunter's movement
        character.Perform("StopMovement", gameObject, null);
        // make transition manually
        character.Transit(CharacterState.Casting);
        // assign animator's argument manually
        character.Animator.SetBool("Throwing", true);
        hasHook = false;
    }

    /* Return the hook to hunter, server-side only */
    public void ReturnHook()
    {
        if (!isServer) return;
        if (hasHook) return;
        hasHook = true;
        RpcReturnHook();
    }

    /* Sync status to rpc */
    [ClientRpc]
    void RpcReturnHook()
    {
        hasHook = true;
        character.Animator.SetBool("Throwing", false);
        // IMPORTANT: perform EndCasting after using ability
        character.Perform("EndCasting", gameObject, null);
    }

```