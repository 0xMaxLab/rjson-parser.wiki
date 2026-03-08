## Description
The `#states` command uses the raptor [State Machine](https://github.com/coldrockgames/gml-raptor/wiki/StateMachine) in order to add the specified states.
> [!NOTE]
> This Command works best with the SKIN System!

## Syntax
**mem:** _no implementation_ \
**key:**
```JS
{
     "#states:key": {
          "init_state": "<init_state>",
          "states": [
               { "name": "<name>", "on_enter": "#script:<on_enter>", "on_step": "#script:<on_step>", "on_leave": "#script:<on_leave>" },
               <state_def1>,
               <state_def2>,
               ...
               <state_defx>
          }
     }
}
```
### Param(s)
**init_state (optional):** The first state that is going to be set.

**state_def:** Definition of a state that is going to be added.
* **on_enter (optional):** event scriptor script
* **on_step (optional):** event scriptor script
* **on_leave (optional):** event scriptor script

## Example
### Before Apply
```JS
var init = {
     "#states:state_def": {
          "init_state": "idle",
          "states": [
               { "name": "idle", "on_enter": "#script:spider/idle_enter" },
               { "name": "move", "on_step": "#script:spider/move_step" }
          }
     }
}
```
### After Late Apply
```JS
var obj = instance_create(20, 20, "MyLayer", Spider, init);

// init struct
{
     "state_def": {
          "init_state": "idle",
          "states": [
               { "name": "idle", "on_enter": _script function_ },
               { "name": "move", "on_step": _script funciton_ }
          }
     }
}
```

---

### Author’s Recommendation: next read [[#ui_root]]