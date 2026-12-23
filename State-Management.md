## State Management

After implementing your device, you'll need to read and update its state for both Flow A (handlers) and Flow B (external changes).

There are two ways to read cluster state.

### Method 1: API Method (Recommended)

Read the live state from Homebridge. Known cluster names provide typed return values via `ClusterStateMap`:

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

If you extend `BaseMatterAccessory`, `this.readState('onOff')` does the same (see [Typed Helpers](#typed-helpers-in-basematteraccessory) below).

**When to use**: whenever you need the current value - this is what the example plugin does.

**Note**: Returns `undefined` if the accessory or cluster is not found.

### Method 2: The `clusters` Object (Not Reliable)

```typescript
const isOn = accessory.clusters.onOff.onOff
```

> [!WARNING]
> `accessory.clusters` is the starting state you passed in, plus the updates your own plugin makes. It does not follow changes made from a controller, and after a restart it does not hold the cached state Homebridge restored. Do not use it to read the current value.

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
  - Command/action handlers with no direct attribute mapping: `pause()`, `resume()`, etc.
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
api.matter?.clusterNames.CarbonDioxideConcentrationMeasurement
api.matter?.clusterNames.FormaldehydeConcentrationMeasurement
api.matter?.clusterNames.NitrogenDioxideConcentrationMeasurement
api.matter?.clusterNames.OzoneConcentrationMeasurement
api.matter?.clusterNames.Pm1ConcentrationMeasurement
api.matter?.clusterNames.Pm10ConcentrationMeasurement
api.matter?.clusterNames.Pm25ConcentrationMeasurement
api.matter?.clusterNames.RadonConcentrationMeasurement
api.matter?.clusterNames.TotalVolatileOrganicCompoundsConcentrationMeasurement
api.matter?.clusterNames.TemperatureMeasurement
api.matter?.clusterNames.RelativeHumidityMeasurement
api.matter?.clusterNames.IlluminanceMeasurement
api.matter?.clusterNames.FlowMeasurement
api.matter?.clusterNames.PressureMeasurement
api.matter?.clusterNames.OccupancySensing
api.matter?.clusterNames.BooleanState
api.matter?.clusterNames.SmokeCoAlarm
```

### Robotic Vacuum Cleaner Clusters
```typescript
api.matter?.clusterNames.RvcRunMode
api.matter?.clusterNames.RvcOperationalState
api.matter?.clusterNames.RvcCleanMode
api.matter?.clusterNames.ServiceArea
```

### Power and Energy Clusters
```typescript
api.matter?.clusterNames.PowerSource
api.matter?.clusterNames.ElectricalPowerMeasurement
api.matter?.clusterNames.ElectricalEnergyMeasurement
api.matter?.clusterNames.PowerTopology
api.matter?.clusterNames.WaterHeaterMode
api.matter?.clusterNames.WaterHeaterManagement
api.matter?.clusterNames.DeviceEnergyManagement
api.matter?.clusterNames.DeviceEnergyManagementMode
api.matter?.clusterNames.EnergyEvse
api.matter?.clusterNames.EnergyEvseMode
api.matter?.clusterNames.MeterIdentification
```

### Closures, Media and Switches
```typescript
api.matter?.clusterNames.ClosureControl
api.matter?.clusterNames.ValveConfigurationAndControl
api.matter?.clusterNames.MediaPlayback
api.matter?.clusterNames.KeypadInput
api.matter?.clusterNames.Switch
```

### Pump & Other
```typescript
api.matter?.clusterNames.PumpConfigurationAndControl
```

### Identification
```typescript
api.matter?.clusterNames.Identify
api.matter?.clusterNames.Descriptor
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
