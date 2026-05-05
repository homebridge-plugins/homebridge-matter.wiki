## State Management

After implementing your device, you'll need to read and update its state for both Flow A (handlers) and Flow B (external changes).

There are two ways to read cluster state:

### Method 1: Direct Property Access (Recommended)

Access cluster attributes directly from the accessory object:

```typescript
// Read power state
const isOn = accessory.clusters.onOff.onOff // boolean

// Read brightness
const level = accessory.clusters.levelControl.currentLevel // 1-254
const percent = Math.round((level / 254) * 100) // Convert to percentage

// Read color
const hue = accessory.clusters.colorControl.currentHue // 0-254
const saturation = accessory.clusters.colorControl.currentSaturation // 0-254
```

**When to use**: This is the recommended approach in most cases when you have a reference to the accessory object.

**Benefits**:
- ✅ Simple and direct
- ✅ TypeScript autocomplete works well
- ✅ No additional function call overhead
- ✅ Used in all official examples

### Method 2: API Method (Special Cases)

Use the API method when you don't have a reference to the accessory object. Known cluster names provide typed return values via `ClusterStateMap`:

```typescript
// Read state by UUID — return type is Partial<OnOffState> | undefined
const state = await api.matter?.getAccessoryState(uuid, api.matter?.clusterNames.OnOff)
if (state) {
  const isOn = state.onOff // TypeScript knows this is boolean
}

// Read brightness — return type is Partial<LevelControlState> | undefined
const levelState = await api.matter?.getAccessoryState(uuid, api.matter?.clusterNames.LevelControl)
if (levelState) {
  const level = levelState.currentLevel // TypeScript knows this is number
}
```

**When to use**:
- When you only have the UUID (not the accessory object)
- After plugin restart, when you need to read the state but have lost local variables
- When multiple parts of code need to access the same accessory state
- For debugging and logging utilities

**Note**: Returns `undefined` if the accessory or cluster is not found.

## Updating State

Use `updateAccessoryState()` to manually update cluster attributes. Known cluster names provide **typed autocomplete** for attribute names and values via `ClusterStateMap`:

```typescript
// Typed — autocomplete shows valid attributes for the OnOff cluster
await api.matter?.updateAccessoryState(
  accessory.UUID,
  api.matter?.clusterNames.OnOff, // or just 'onOff' — both work with autocomplete
  { onOff: true } // TypeScript validates this attribute exists on OnOffState
)
```

### When to Use

1. **External changes (Flow B)** - When your physical device changes state externally (most common use case)
2. **Side effects in handlers** - When a handler needs to update OTHER attributes as a side effect
3. **Command/action handlers** - When handlers don't have a direct attribute mapping (see below)

### Understanding Automatic vs Manual Updates

Homebridge automatically updates state for **attribute-controlling handlers** but requires manual updates for **command/action handlers**:

- **✅ Automatic (DO NOT manually update)**:
  - Handlers that directly control an attribute: `on()`, `off()`, `moveToLevel()`, etc.
  - Homebridge knows exactly what attribute to update based on the handler name
  - Example: `on()` automatically sets `onOff` to `true`

- **⚠️ Manual Required (MUST manually update)**:
  - Command/action handlers with no direct attribute mapping: `pause()`, `resume()`, `start()`, `stop()`, etc.
  - These handlers affect the state in ways Homebridge can't automatically infer
  - Example: `pause()` must manually set `operationalState` to `2` (Paused)

### Examples

#### Automatic Update - DO NOT Manually Update

```typescript
// ✅ Automatic update - DO NOT manually update
handlers: {
  onOff: {
    on: async () => {
      await myDeviceAPI.turnOn()
      // ✅ onOff automatically set to true by Homebridge

      // ❌ WRONG: Don't do this!
      // await api.matter?.updateAccessoryState(uuid, api.matter?.clusterNames.OnOff, { onOff: true })
    },
  },
}
```

#### Manual Update Required for Command Handlers

```typescript
// ✅ Manual update REQUIRED for command handlers
handlers: {
  rvcOperationalState: {
    pause: async () => {
      await myVacuumAPI.pause()

      // ✅ MUST manually update - Homebridge can't infer this!
      await api.matter?.updateAccessoryState(
        uuid,
        api.matter?.clusterNames.RvcOperationalState,
        { operationalState: 2 } // 2 = Paused
      )
    },
  },
}
```

#### Side Effect Updates

If your physical light always resets to 100% brightness when turned on:

```typescript
handlers: {
  onOff: {
    on: async () => {
      await myLightAPI.turnOn()

      // ✅ VALID: Update brightness as a side effect
      // The light physically resets to 100%, so update Matter to match
      await api.matter?.updateAccessoryState(
        accessory.UUID,
        api.matter?.clusterNames.LevelControl,
        { currentLevel: 254 }  // 100% brightness
      )

      // ❌ WRONG: Don't update onOff - it's automatically updated
      // await api.matter?.updateAccessoryState(
      //   accessory.UUID,
      //   api.matter?.clusterNames.OnOff,
      //   { onOff: true }  // Redundant and unnecessary
      // )
    },
  },
}
```

## Available Cluster Names

Use these constants with `updateAccessoryState()` and `getAccessoryState()` for type safety:

```typescript
// Common examples
api.matter?.clusterNames.OnOff
api.matter?.clusterNames.LevelControl
api.matter?.clusterNames.ColorControl
api.matter?.clusterNames.Thermostat
// ... see full list below
```

<details>
<summary><strong>Click to see all available cluster names</strong></summary>

### Control Clusters
```typescript
api.matter?.clusterNames.OnOff
api.matter?.clusterNames.LevelControl
api.matter?.clusterNames.ColorControl
api.matter?.clusterNames.DoorLock
api.matter?.clusterNames.WindowCovering
api.matter?.clusterNames.Thermostat
api.matter?.clusterNames.FanControl
```

### Sensor Clusters
```typescript
api.matter?.clusterNames.AirQuality
api.matter?.clusterNames.CarbonMonoxideConcentrationMeasurement
api.matter?.clusterNames.NitrogenDioxideConcentrationMeasurement
api.matter?.clusterNames.OzoneConcentrationMeasurement
api.matter?.clusterNames.Pm10ConcentrationMeasurement
api.matter?.clusterNames.Pm25ConcentrationMeasurement
api.matter?.clusterNames.TemperatureMeasurement
api.matter?.clusterNames.RelativeHumidityMeasurement
api.matter?.clusterNames.IlluminanceMeasurement
api.matter?.clusterNames.OccupancySensing
api.matter?.clusterNames.BooleanState
api.matter?.clusterNames.SmokeCoAlarm
```

### Robotic Vacuum Cleaner Clusters
```typescript
api.matter?.clusterNames.RvcRunMode
api.matter?.clusterNames.RvcOperationalState
api.matter?.clusterNames.RvcCleanMode
```

### Pump & Other
```typescript
api.matter?.clusterNames.PumpConfigurationAndControl
```

### Identification
```typescript
api.matter?.clusterNames.Identify
```

### Device Information (Read-Only)
These are set during registration and cannot be updated:
```typescript
api.matter?.clusterNames.BasicInformation
api.matter?.clusterNames.BridgedDeviceBasicInformation
```

</details>

## Typed Helpers in BaseMatterAccessory

If you extend `BaseMatterAccessory` (from the example plugin — see [`src/devices/BaseMatterAccessory.ts`](https://github.com/homebridge-plugins/homebridge-matter/blob/latest/src/devices/BaseMatterAccessory.ts)), typed helper methods are available for both reading and writing state, plus prefixed logging:

```typescript
// updateState — typed overloads provide autocomplete for attribute names
await this.updateState('onOff', { onOff: true })
await this.updateState('levelControl', { currentLevel: 200 })

// readState — returns typed state for known clusters
const state = await this.readState('onOff') // Partial<OnOffState> | undefined
if (state?.onOff) {
  this.logInfo('light is on')
}

// Both support partId for composed devices
await this.updateState('onOff', { onOff: true }, 'outlet-1')
const outletState = await this.readState('onOff', 'outlet-1')
```

Logging helpers automatically prefix every line with `[displayName]` so log output stays readable in multi-device plugins:

```typescript
this.logInfo('initialized.')                       // [My Light] initialized.
this.logDebug('command received:', request)        // [My Light] command received: { ... }
this.logWarn('battery low:', percent)              // [My Light] battery low: 15
this.logError('failed to turn on:', error)         // [My Light] failed to turn on: ...
```

`updateState` and `readState` are thin wrappers around `MatterAPI.updateAccessoryState()` / `getAccessoryState()` that automatically pass `this.UUID` and use the non-undefined `this.matter` reference cached by the base class. They also accept either a string cluster name or `this.matter.clusterNames.X` constant — both yield the same typed autocomplete.

> Inside subclass methods, `this.matter` is non-undefined — no optional chaining needed. See [Working with `api.matter`](Core-Concepts#working-with-apimatter) for the rationale.

---

## Updating Multiple Properties

Update each cluster separately:

```typescript
// Update power state
await api.matter?.updateAccessoryState(
  accessory.UUID,
  api.matter?.clusterNames.OnOff,
  { onOff: true }
)

// Update brightness
await api.matter?.updateAccessoryState(
  accessory.UUID,
  api.matter?.clusterNames.LevelControl,
  { currentLevel: 200 }
)

// Update multiple attributes in the same cluster
await api.matter?.updateAccessoryState(
  accessory.UUID,
  api.matter?.clusterNames.ColorControl,
  {
    currentHue: 180,
    currentSaturation: 254,
    colorMode: api.matter?.types.ColorControl.ColorMode.CurrentHueAndCurrentSaturation
  }
)
```
