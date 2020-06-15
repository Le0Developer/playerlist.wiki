Welcome to the playerlist wiki!

# API

API based on v1.1.2

## plist.gui

### plist.gui.Checkbox
plist.gui.Checkbox(`varname`, `name`, `value`)

Creates a Checkbox for all players. Can be accessed by `varname`.
Returns original gui object for further modifications, such as setting description or changing position.

### plist.gui.Slider
plist.gui.Slider(`varname`, `name`, `value`, `min`, `max`, `step` = 1)

`step` defaults to 1

### plist.gui.ColorPicker
plist.gui.ColorPicker(`varname`, `name`, `r`, `g`, `b`, `a`)

When getting and setting a ColorPicker, you need tu put rgba into a table.
```lua
plist.gui.ColorPicker('esp.color', 'ESP Color', 255, 0, 0, 255)

local set = plist.GetByIndex(playerindex)

print( set.get('esp.color') ) -- -> {255, 0, 0, 255}
set.set('esp.color', {0, 255, 0, 255})
print( set.get('esp.color') ) -- -> {0, 255, 0, 255}
```

### plist.gui.Text
plist.gui.Text(`varname`, `text`)

### plist.gui.Combobox
plist.gui.Combobox(`varname`, `name`, ...)

### plist.gui.Button
plist.gui.Button(`name`, `callback`)

`callback` get's called with the uid of the selected player.

### plist.gui.Editbox
plist.gui.Editbox(`varname`, `name`)

### plist.gui.Multibox
plist.gui.Multibox(`name`)

### plist.gui.Multibox_Checkbox
plist.gui.Multibox_Checkbox(`parent`, `varname`, `name`, `value`)

`parent` is the original gui object returned by `plist.gui.Multibox`.

### plist.gui.Delete
plist.gui.Delete(`object`)

`object` is the original gui object of the object you want to remove.

You should call this function in your `Unload`-callback, to prevent ghost/duplicate guiobjects.

## plist.GetByUserID
plist.GetByUserID(`userid`)

Returns a [Settings Wrapper](<#settings-wrapper>)

## plist.GetByUserIndex
plist.GetByUserIndex(`index`)

Returns a [Settings Wrapper](<#settings-wrapper>)

## plist.GetSelected
plist.GetSelected()

Returns the currently selected player's [settings wrapper](<#settings-wrapper>).

## plist.GetSelectedIndex
plist.GetSelectedIndex()

Returns the currently selected player's index.

## plist.GetSelectedUserID
plist.GetSelectedUserID()

Returns the currently selected player's userid.

---

## Settings Wrapper
`set` is an instance of `Settings Wrapper`.

### set.get
set.get(`varname`)

Returns the value for `varname` for the player.

### set.set
set.set(`varname`, `value`)

Sets the value for `varname` to `value` for the player.
