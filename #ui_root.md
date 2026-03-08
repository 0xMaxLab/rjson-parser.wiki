## Description
The `#ui_root` command uses the raptor [UI System](https://github.com/coldrockgames/gml-raptor/wiki/UI-Subsystem) in order to add the specified controls on the `UI_ROOT`. \
For this example I am going to use the [SKIN System](https://github.com/coldrockgames/gml-raptor/wiki/UI-Skins) since it will be easier, so make sure to understand this system first.

## Syntax
**mem:** _no implementation_ \
**key:**
```JS
{
     #ui_root:key": {
         "style": [
               [ <ui_asset>, <init>, <ui_controls>]
               <ui_control_def2>
               <ui_control_def3>
               ...
               <ui_control_defx>
          ]
     }
}
```
### Param(s)
**ui_control_def:** Definition of a UI control that is going to be added.
* **ui_asset:** UI object that is going to be used.
* **init:** init struct
* **ui_controls:** Definition of sub UI controls.
> [!IMPORTANT]
> The parameter 'ui_controls' can only be used if the parent controls as a type of `_baseContainerControl`. \
> Check out [Available Controls](https://github.com/coldrockgames/gml-raptor/wiki/UI-Subsystem#available-controls) in order to get a better understanding.

## Example
### Before Apply
```JS
// somewere in the skin definition:
{
    "MainRoomController": {
         "#ui_root:header": {
              "style": [
                    [ "#asset:Panel", { "skin_flavor": "header_bar", },
                          [ "#asset:Label", { "dock": "#enum:dock.left", "margin_left": 16, "scribble_text_align": "[fa_middle][fa_left]" } ],
                                [ "#asset:ImageButton", {
                                        "sprite_to_use": "#asset:sprSettingsIcon",
                                        "tooltip_text": "=tooltips/settings",
                                        "on_left_click": "#script:ui/open_settings",
                                        "max_width": 64,
                                        "max_height": 64,
                                        "align": [ 1, 2, -16 ] }
                                 ]
                          ]
                     ]
               ]
          }
     },
     "Panel.header_bar": {
           "dock": "#enum:dock.top", 
           "is_touchable": true,
           "margin_bottom": 4,
           "max_height": 64,
           "sprite_index": "#asset:sprHeaderBar"
    }
}
```
### After Late Apply
```JS
// somewere in the skin definition:
{
    "MainRoomController": {
         "header": {
              "style": [
                    [ _asset Panel id_, { "skin_flavor": "header_bar", },
                          [ _asset Label id_, { "dock": _enum value_, "margin_left": 16, "scribble_text_align": "[fa_middle][fa_left]" } ],
                                [ _asset ImageButton id_, {
                                        "sprite_to_use": _sprite id_,
                                        "tooltip_text": "=tooltips/settings",
                                        "on_left_click": _script function_,
                                        "max_width": 64,
                                        "max_height": 64,
                                        "align": [ 1, 2, -16 ] }
                                 ]
                          ]
                     ]
               ]
          }
     },
     "Panel.header_bar": {
           "dock": _enum value_, 
           "is_touchable": true,
           "margin_bottom": 4,
           "max_height": 64,
           "sprite_index": _sprite id_
    }
}
```

---

### Author’s Recommendation: next read [[#ui]]