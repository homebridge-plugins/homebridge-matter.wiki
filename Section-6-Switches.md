## Section 6: Switches & Controllers

Matter Specification § 6 - Input devices and control interfaces.

---

## On/Off Switch

| Property                 | Value                                                                     |
|--------------------------|---------------------------------------------------------------------------|
| **Device Type**          | `api.matter?.deviceTypes.OnOffSwitch`                                     |
| **Description**          | A switch capable of being switched on or off.                             |
| **Matter Specification** | § 6.1                                                                     |

### `OnOff` Cluster

Controls the power state of the switch.

#### Attributes

| Attribute | Type    | Range/Values    | Description                      |
|-----------|---------|-----------------|----------------------------------|
| `onOff`   | boolean | `true`, `false` | Power state (true=on, false=off) |

#### Reading State

```typescript
const isOn = (await api.matter!.getAccessoryState(accessory.UUID, 'onOff'))?.onOff
```

<details>
<summary><h4>Handlers</h4></summary>

```typescript
handlers: {
  onOff: {
    /**
     * Called when user turns switch ON via Home app
     */
    on: async () => {
      // Control your physical device
      await mySwitchAPI.turnOn()
      // State automatically updated by Homebridge
    },

    /**
     * Called when user turns switch OFF via Home app
     */
    off: async () => {
      // Control your physical device
      await mySwitchAPI.turnOff()
      // State automatically updated by Homebridge
    },
  },
}
```

</details>

---

## Generic Switch

| Property                 | Value                                                                     |
|--------------------------|---------------------------------------------------------------------------|
| **Device Type**          | `api.matter?.deviceTypes.GenericSwitch`                                   |
| **Description**          | A stateless button or remote (e.g. Pico remote, scene controller).        |
| **Matter Specification** | § 6.6                                                                     |
| **Available since**      | Homebridge 2.0.0                                                          |

Use `GenericSwitch` for **stateless** input devices — physical buttons that fire press/release events but don't have a persistent on/off state. Reach for `OnOffSwitch` only when the device has actual switch state (e.g. a wall switch toggling a load).

### `Switch` Cluster

The Switch cluster represents the current physical position of the button. The Matter.js `SwitchServer` watches this attribute and **automatically fires the press/release events** — plugins do *not* register handlers, they trigger events by changing the attribute via the helpers below.

#### Attributes

| Attribute           | Type   | Range/Values                                            | Description                                       |
|---------------------|--------|---------------------------------------------------------|---------------------------------------------------|
| `currentPosition`   | number | `0` (released) … `numberOfPositions - 1` (pressed)      | Which button position is currently active.        |
| `numberOfPositions` | number | `≥ 2`                                                   | Total positions including the released state (`0`). |

For a single-button remote, set `numberOfPositions: 2` (`0` = released, `1` = pressed). For a 3-button remote, set `numberOfPositions: 4` (`0` = released, `1`/`2`/`3` = each button).

### Auto-emitted events

When `currentPosition` changes, the Matter.js `SwitchServer` fires:

| Event                | Triggered by                                                                              |
|----------------------|-------------------------------------------------------------------------------------------|
| `initialPress`       | A press transition (`0` → `n`).                                                           |
| `shortRelease`       | A release (`n` → `0`) within the `longPressDelay` window (Matter.js default: 2000 ms).    |
| `longPress`          | The button has been held for `longPressDelay`. Comes before `longRelease`.                |
| `longRelease`        | A release after the `longPressDelay` window has elapsed.                                  |
| `multiPressComplete` | The presses have stopped (after `multiPressDelay`, default 300 ms). Carries the number of presses, which is 1 for a single press. |

### Triggering events from your plugin

The plugin uses `BaseMatterAccessory` and exposes typed helpers in [`GenericSwitchAccessory`](https://github.com/homebridge-plugins/homebridge-matter/blob/latest/src/devices/GenericSwitchAccessory.ts) that wrap `api.matter?.switch.emit` and `api.matter?.switch.emitGesture`:

```typescript
// Low-level: a manual press/release pair
await this.matter.switch.emit(this.UUID, 'press', { position: 1 })
await this.matter.switch.emit(this.UUID, 'release')

// High-level: a gesture (translated to the right press/release sequence)
await this.matter.switch.emitGesture(this.UUID, 'singlePress')
await this.matter.switch.emitGesture(this.UUID, 'doublePress')
await this.matter.switch.emitGesture(this.UUID, 'longPress')
```

Outside a `BaseMatterAccessory` subclass, use the same API via the optional-chained `api.matter?.switch.emit(...)` / `emitGesture(...)`.

### Multi-button remote

To model a 3-button remote, set `numberOfPositions` and pass the button index as `position`:

```typescript
clusters: {
  switch: {
    currentPosition: 0,
    numberOfPositions: 4, // 0 + buttons 1, 2, 3
  },
},
```

Then trigger each button via the `position` option:

```typescript
await this.matter.switch.emitGesture(this.UUID, 'singlePress', { position: 1 })
await this.matter.switch.emitGesture(this.UUID, 'singlePress', { position: 2 })
await this.matter.switch.emitGesture(this.UUID, 'longPress',   { position: 3 })
```

### Composed devices

If you need several buttons exposed as separate child accessories (rather than a single multi-position switch), declare each button as a `parts` entry with `deviceType: matter.deviceTypes.GenericSwitch`, and pass the part's id as `partId` when emitting:

```typescript
await this.matter.switch.emitGesture(this.UUID, 'singlePress', { partId: 'button-top' })
```

See [Custom Devices](Custom-Devices) for the composed-device pattern.
