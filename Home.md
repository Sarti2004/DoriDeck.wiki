## Why use DoriDeck?

It lets you run Dorico commands, recorded macros, action sequences, and custom Lua code with a button press. The goal is simple: spend less time digging through menus or remembering shortcuts, and more time working on the music.

There are already several good ways to use a Stream Deck or similar controller with Dorico. DoriDeck takes a slightly different approach, with an emphasis on flexibility and building your own workflows.

### Run commands without creating shortcuts first

A DoriDeck button can call a Dorico command or recorded macro directly.

You do not have to assign a keyboard shortcut in Dorico before the command can be used. This is especially handy for commands you only use occasionally, or when you are running out of sensible key combinations.

Of course, you can still add a keyboard shortcut to the same Macro Deck button when that is useful. DoriDeck actions can live alongside keyboard input and actions from other extensions.

### Put several actions on one button

Macro Deck allows multiple actions to be assigned to a single button, so you are not limited to one Dorico command at a time.

For example, one button could:

1. Select all music in the current flow.
2. Filter the selection to dynamics.
3. Delete the selected dynamics.
4. Switch to another profile or folder.

You can mix DoriDeck commands and macros with regular Macro Deck actions, keyboard shortcuts, delays, profile changes, and actions provided by other extensions.

This makes it possible to build complete little workflows instead of creating a separate button for every individual step.

### Apply an action to every flow

Commands, recorded macros, and custom actions can be run across **all flows in the current project**.

This is useful for project-wide cleanup tasks, such as removing a particular type of notation, updating repeated settings, or applying the same operation to every movement or song.

Enable **Apply to all flows** in the action settings, and DoriDeck will go through the flows and run the selected action in each one.

This appears to be a fairly unusual feature among the currently available Dorico controller tools. I have not found another publicly documented controller that offers a general “run this action in every flow” option.

As with any project-wide automation, save your project before running an unfamiliar action across all flows.

### Use raw Lua when the built-in actions are not enough

Advanced users can save raw Lua code directly inside an action.

The Lua code can include values taken from:

* Macro Deck variables
* User-defined variables
* Dorico-related variables
* Values entered specifically for that button

This means one script can be reused with different settings instead of creating a separate script for every variation.

You can start with a small Dorico command, paste in part of a recorded macro, or build a more advanced Lua action with injected values.

## What can I build with it?

A few examples:

* Run a frequently used Dorico command without assigning a shortcut.
* Trigger one of your recorded Dorico macros.
* Run a sequence of commands from a single button.
* Remove dynamics or slurs from every flow.
* Keep only the top or bottom notes of selected chords.
* Force stems up or down.
* Insert system or frame breaks.
* Open Engraving, Notation, or Layout Options.
* Add commonly used dynamics, playing techniques, ornaments, or text.
* Combine Dorico actions with keyboard shortcuts and other Macro Deck extensions.
* Run reusable Lua actions with values supplied by the button.
