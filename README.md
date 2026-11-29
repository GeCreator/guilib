# GuiLib

> A tiny event-driven behaviour layer for Defold GUI nodes.

GuiLib lets you turn ordinary `.gui` nodes into interactive elements without writing
`gui.pick_node` boilerplate. Bind `pressed`, `hold`, `released`, `hover`, `enter`,
`leave`, `click_outside`, or any custom input action to a node and react with a callback.

```lua
self.guilib.on("play_button", "pressed", function(action)
  print("pressed:", gui.get_id(action.node))
end)
```

---

## Features

- **Node-based events** — attach behaviour directly to a node or node id.
- **Built-in gestures** — `pressed`, `hold`, `released`, `hover`, `enter`, `leave`, `click_outside`.
- **Custom actions** — bind any `action_id`, such as `hash("touch")`, `hash("mouse_wheel_up")`, or `hash("key_space")`.
- **Global handlers** — listen for actions regardless of which node is under the pointer.
- **Input catching** — the first matching element consumes the event; return values control propagation.
- **Zero configuration** — one file, no dependencies.
- **Inspectable** — `dump()` prints everything currently registered.

---

## Installation

Copy the `guilib` folder into your Defold project so the file is available as
`guilib/guilib.lua`, then require it:

```lua
local GuiLib = require("guilib.guilib")
```

Alternatively, add this repository as a library dependency in `game.project`.

---

## Quick start

```lua
local GuiLib = require("guilib.guilib")

function init(self)
  -- Required for on_input to reach this script
  msg.post(".", "acquire_input_focus")

  self.guilib = GuiLib()

  self.guilib.on("box", "pressed", function(action)
    print("pressed", gui.get_id(action.node))
  end)
end

function on_input(self, action_id, action)
  return self.guilib.on_input(action_id, action)
end
```

> Always forward input and return the result. That is how GuiLib reports whether
> the input was consumed.

---

## API

### `GuiLib()`

Creates a new, independent manager instance. Each instance keeps its own list of
registered nodes and handlers.

```lua
self.guilib = GuiLib()
```

### `guilib.on(id, event, handler)`

Binds a handler to a node and an event.

| Argument | Type | Description |
| --- | --- | --- |
| `id` | `node \| string \| nil` | Node, node id, or `nil` for a global handler. |
| `event` | `string \| hash` | Built-in event name or any input `action_id`. |
| `handler` | `function(action)` | Callback invoked when the event fires. |

```lua
self.guilib.on("box", "pressed", on_pressed)          -- by node id
self.guilib.on(node, "hover", on_hover)               -- by node
self.guilib.on(nil, hash("key_escape"), on_escape)    -- global
```

### `guilib.on_input(action_id, action)`

Dispatches an input update to global handlers and registered elements. Call it from
your `on_input` and return its result.

```lua
function on_input(self, action_id, action)
  return self.guilib.on_input(action_id, action)
end
```

### `guilib.dump()`

Pretty-prints every registered node and its bound events. Useful while debugging.

```lua
self.guilib.dump()
-- guilib.dump():
-- play_button:
--   -> pressed
--   -> released
--   -> enter
```

---

## Events

| Event | Fires when | Extra fields |
| --- | --- | --- |
| `pressed` | A primary press (mouse or touch) starts over the node. | |
| `hold` | Every input update while the press is still held. | |
| `released` | The held press is released. | `action.is_picked` — pointer was over the node at release. |
| `enter` | The pointer moves onto the node. | |
| `leave` | The pointer moves off the node. | |
| `hover` | Every input update while the pointer is over the node. | |
| `click_outside` | A press starts outside the node. | |
| `hash("...")` | The matching input action occurs. | |

Custom actions that carry coordinates (`touch`, mouse buttons, mouse wheel) only fire
when the pointer is over the node. Actions without coordinates (keyboard actions) fire
regardless of pointer position.

```lua
self.guilib.on("box", hash("touch"), function(action)
  print("touch", action.pressed, action.released)
end)

self.guilib.on("box", hash("mouse_wheel_up"), function()
  print("wheel up over box")
end)

self.guilib.on("box", hash("key_space"), function()
  print("space pressed")
end)
```

---

## The action table

Every handler receives the original Defold `action` table with a few additions:

| Field | Description |
| --- | --- |
| `action.node` | The node that triggered the event. |
| `action.pressed_action` | Table of currently pressed action ids. |
| `action.is_picked` | Set on `released`: whether the pointer was over the node. |
| `action.x`, `action.y` | Pointer position, when available. |
| `action.pressed`, `action.released` | Raw input state. |
| `action.value` | Raw input value, when available. |

```lua
self.guilib.on("box", "released", function(action)
  if action.is_picked then
    print("clicked inside the box")
  else
    print("released outside the box")
  end
end)
```

---

## Global handlers

Pass `nil` as the id to listen for an action anywhere on the screen. Global handlers
run before node handlers.

```lua
self.guilib.on(nil, hash("key_escape"), function(action)
  print("escape pressed")
end)
```

Unlike node handlers, a global handler does not consume input unless it returns a value.

---

## Input catching and return values

When a handler is invoked, GuiLib stops checking the remaining elements. The value
returned by the handler becomes the return value of `on_input`:

| Handler returns | Result |
| --- | --- |
| nothing (`nil`) | `on_input` returns `true` — input consumed. |
| `true` | `on_input` returns `true` — input consumed. |
| `false` | `on_input` returns `false` — input not consumed, but processing stops. |
| any other value | Returned as-is from `on_input`. |

Elements are checked in reverse registration order: the most recently registered node
is checked first. This makes it easy to let popups and overlays win over the UI behind them.

Disabled nodes (`gui.is_enabled(node) == false`) are skipped automatically.

---

## Complete example

A button with hover, press, and release visuals:

```lua
local GuiLib = require("guilib.guilib")

function init(self)
  msg.post(".", "acquire_input_focus")

  self.guilib = GuiLib()

  self.guilib.on("play", "enter", function(action)
    gui.play_flipbook(action.node, "button_hover")
  end)

  self.guilib.on("play", "leave", function(action)
    gui.play_flipbook(action.node, "button_normal")
  end)

  self.guilib.on("play", "pressed", function(action)
    gui.play_flipbook(action.node, "button_pressed")
  end)

  self.guilib.on("play", "released", function(action)
    gui.play_flipbook(action.node, "button_hover")
    if action.is_picked then
      print("play clicked")
    end
  end)
end

function on_input(self, action_id, action)
  return self.guilib.on_input(action_id, action)
end
```

---

## How it works

GuiLib keeps a registry keyed by `gui.get_id(node)`. The first time you bind an event
to a node, it creates an element that remembers whether the node is currently hovered
and pressed. On every input update it uses `gui.pick_node` to determine what the pointer
is over, then dispatches the matching events. Nothing else is required from your scene.
