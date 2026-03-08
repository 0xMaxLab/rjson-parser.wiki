## Description
The `#ui` command works very similiar to [[#ui_root]], with exception that the specified controls are going to be added to the parent control instead of the `UI_ROOT`. \
In fact its commonly used in combination with the [[#ui_root]] command.

## Syntax
**mem:** _no implementation_ \
**key:**
```JS
{
     #ui:key": {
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
                    [ "#asset:Panel", { "skin_flavor": "header_bar", } ]
               ]
          }
     },
     "Panel.header_bar": {
           "dock": "#enum:dock.top", 
           "is_touchable": true,
           "margin_bottom": 4,
           "max_height": 64,
           "sprite_index": "#asset:sprHeaderBar",
           "#ui:panel_def": {
                 "style": [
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
           }
     }
}
```
### After Late Apply
```JS
// somewere in the skin definition:
{
    "MainRoomController": {
         "#ui_root:header": {
              "style": [
                    [ _asset Panel id_, { "skin_flavor": "header_bar", } ]
               ]
          }
     },
     "Panel.header_bar": {
           "dock": _enum value_, 
           "is_touchable": true,
           "margin_bottom": 4,
           "max_height": 64,
           "sprite_index": _sprite id_,
           "panel_def": {
                 "style": [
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
           }
     }
}
```

---

### Author’s Recommendation: next read [[Create a Module]]