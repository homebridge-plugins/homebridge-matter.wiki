## Matter Types

Homebridge provides access to the Matter.js cluster types it uses via `api.matter?.types` (the same object as `api.matter?.clusters`). This gives you type-safe access to enums, types, and constants.

### Accessing Types

Matter types are available directly on the API - no imports needed:

```typescript
// Use types with cluster names for type-safe updates
api.matter?.updateAccessoryState(
  uuid,
  api.matter?.clusterNames.FanControl,
  { fanMode: api.matter?.types.FanControl.FanMode.High }
)

// Everything is under api.matter
api.matter?.updateAccessoryState(
  uuid,
  api.matter?.clusterNames.Thermostat,
  { systemMode: api.matter?.types.Thermostat.SystemMode.Heat }
)
```

**Consistent API Pattern**:
- `api.matter?.deviceTypes.*` - Device type definitions
- `api.matter?.clusterNames.*` - Cluster name constants (strings)
- `api.matter?.types.*` - Matter.js type definitions and enums
- All accessible from `api.matter` - no separate imports required

### Discovering Available Values

Three ways to discover enum values:

1. **TypeScript Autocomplete**: Type `api.matter?.types.FanControl.` and see suggestions
2. **Matter.js Reference**: https://github.com/matter-js/matter.js
3. **Matter Specification**: https://csa-iot.org/developer-resource/specifications-download-request/

### All Available Clusters

`api.matter?.types` holds 34 clusters (24 before Homebridge v2.5.1) - not every Matter cluster:

`AirQuality`, `BooleanState`, `CarbonMonoxideConcentrationMeasurement`, `ClosureControl`, `ColorControl`, `DeviceEnergyManagement`, `DoorLock`, `ElectricalEnergyMeasurement`, `ElectricalPowerMeasurement`, `EnergyEvse`, `FanControl`, `KeypadInput`, `LevelControl`, `MediaPlayback`, `NitrogenDioxideConcentrationMeasurement`, `OnOff`, `OzoneConcentrationMeasurement`, `Pm10ConcentrationMeasurement`, `Pm25ConcentrationMeasurement`, `PowerTopology`, `RvcOperationalState`, `Thermostat`, `ValveConfigurationAndControl`, `WindowCovering`

From Homebridge v2.5.1 it also holds `OccupancySensing`, `PowerSource`, `PumpConfigurationAndControl`, `RvcCleanMode`, `RvcRunMode`, `ServiceArea`, `SmokeCoAlarm`, `Switch`, `WaterHeaterManagement` and `WaterHeaterMode`.

```typescript
api.matter?.types.FanControl
api.matter?.types.Thermostat
api.matter?.types.DoorLock
```

For any other cluster (for example `TemperatureMeasurement`), use the number from the device reference pages.

### Common Type Examples

#### DoorLock

```typescript
// Lock states
api.matter?.types.DoorLock.LockState.Locked
api.matter?.types.DoorLock.LockState.Unlocked
api.matter?.types.DoorLock.LockState.Unlatched

// Lock types
api.matter?.types.DoorLock.LockType.DeadBolt
api.matter?.types.DoorLock.LockType.Magnetic
api.matter?.types.DoorLock.LockType.LatchBolt
```

#### FanControl

```typescript
// Fan modes
api.matter?.types.FanControl.FanMode.Off
api.matter?.types.FanControl.FanMode.Low
api.matter?.types.FanControl.FanMode.Medium
api.matter?.types.FanControl.FanMode.High
api.matter?.types.FanControl.FanMode.Auto

// Fan mode sequences
api.matter?.types.FanControl.FanModeSequence.OffLowHigh
api.matter?.types.FanControl.FanModeSequence.OffLowMedHigh
api.matter?.types.FanControl.FanModeSequence.OffHigh
```

#### Thermostat

```typescript
// System modes
api.matter?.types.Thermostat.SystemMode.Off
api.matter?.types.Thermostat.SystemMode.Heat
api.matter?.types.Thermostat.SystemMode.Cool
api.matter?.types.Thermostat.SystemMode.Auto

// Running modes
api.matter?.types.Thermostat.ThermostatRunningMode.Off
api.matter?.types.Thermostat.ThermostatRunningMode.Heat
api.matter?.types.Thermostat.ThermostatRunningMode.Cool
```

#### ColorControl

```typescript
// Colour modes
api.matter?.types.ColorControl.ColorMode.CurrentHueAndCurrentSaturation
api.matter?.types.ColorControl.ColorMode.CurrentXAndCurrentY
api.matter?.types.ColorControl.ColorMode.ColorTemperatureMireds
```

#### Switch (Stateless Input)

Used by `api.matter?.deviceTypes.GenericSwitch` (Matter Spec § 6.6, available since Homebridge 2.0.0). Stateless remotes / buttons report position changes; the Matter.js `SwitchServer` derives the appropriate press / release / multi-press events from those changes, so plugins do **not** register handlers — they trigger events by writing `currentPosition`.

```typescript
// Cluster shape
clusters: {
  switch: {
    currentPosition: 0,    // 0 = released; ≥1 = button position pressed
    numberOfPositions: 2,  // includes the released state (2 for a single button)
  },
}

// Trigger via the api.matter?.switch namespace (or this.matter.switch in a BaseMatterAccessory subclass)
await api.matter?.switch.emit(uuid, 'press', { position: 1 })
await api.matter?.switch.emit(uuid, 'release')
await api.matter?.switch.emitGesture(uuid, 'singlePress' | 'doublePress' | 'longPress')
```

See [Section 6: Switches & Controllers](Section-6-Switches#generic-switch) for full coverage and [API Reference](API-Reference) for the `switch` helper API.

#### Robotic Vacuum

```typescript
// From Homebridge v2.5.1: types.RvcRunMode.ModeTag and types.RvcCleanMode.ModeTag
// On older versions, use the numbers:
// Run mode tags: 16384 = Idle, 16385 = Cleaning, 16386 = Mapping
// Clean mode tags: 16385 = Vacuum, 16386 = Mop, 16387 = VacuumThenMop

// Operational states
api.matter?.types.RvcOperationalState.OperationalState.Stopped
api.matter?.types.RvcOperationalState.OperationalState.Running
api.matter?.types.RvcOperationalState.OperationalState.Paused
api.matter?.types.RvcOperationalState.OperationalState.SeekingCharger
api.matter?.types.RvcOperationalState.OperationalState.Charging
api.matter?.types.RvcOperationalState.OperationalState.Docked
```

## Typed Handler Interfaces (ClusterHandlerMap)

`ClusterHandlerMap` provides typed handler interfaces for all known clusters. When you define handlers on a `MatterAccessory`, TypeScript automatically infers the correct method names and argument types:

```typescript
handlers: {
  onOff: {
    on: async () => { /* no args */ },
    off: async () => { /* no args */ },
  },
  levelControl: {
    // request is automatically typed as LevelControl.MoveToLevelRequest
    moveToLevelWithOnOff: async (request) => {
      const { level, transitionTime } = request
    },
  },
  colorControl: {
    // Behavior-transformed types — NOT raw MatterRequests
    moveToColorLogic: async (request) => {
      // request is { targetX, targetY, transitionTime }
      const { targetX, targetY } = request
    },
  },
}
```

**Key clusters with typed handlers:**

| Cluster | Handler Methods |
|---------|----------------|
| `onOff` | `on`, `off`, `toggle` |
| `levelControl` | `moveToLevel`, `moveToLevelWithOnOff`, `move`, `step`, `stop`, `moveWithOnOff`¹, `stepWithOnOff`¹, `stopWithOnOff`¹ |
| `colorControl` | `moveToColorLogic`, `moveToHueAndSaturationLogic`, `moveToColorTemperatureLogic`, `moveToHueLogic`, `moveToSaturationLogic`, `stopAllColorMovement` |
| `doorLock` | `lockDoor`, `unlockDoor` |
| `windowCovering` | `upOrOpen`, `downOrClose`, `stopMotion`, `goToLiftPercentage`, `goToTiltPercentage` |
| `thermostat` | `systemModeChange`, `occupiedHeatingSetpointChange`, `occupiedCoolingSetpointChange`, `unoccupiedHeatingSetpointChange`², `unoccupiedCoolingSetpointChange`², `setpointRaiseLower` |
| `fanControl` | `fanModeChange`, `percentSettingChange` |
| `rvcRunMode` | `changeToMode` |
| `rvcCleanMode` | `changeToMode` |
| `rvcOperationalState` | `pause`, `resume`, `goHome` |
| `serviceArea` | `selectAreas`, `skipArea` |
| `identify` | `identify`, `triggerEffect` |

¹ From Homebridge v2.5.1, and optional: without one, the plain `move`, `step` or `stop` handler is called instead. With neither, your `moveToLevelWithOnOff` or `moveToLevel` handler is called with the new level. Brightness changes from Apple Home arrive as `moveToLevelWithOnOff`.

² From Homebridge v2.5.1, for a thermostat with the Occupancy feature.

The `identify` handler gets `identifyTime` in seconds. From Homebridge v2.6.0 it is called again with `identifyTime: 0` if the identify is stopped early. Stop any flashing or sound then, and do not start it again.

A `moveToLevelWithOnOff` can also turn the device on or off. Which handlers are called depends on the ones you add:

- **With a `moveToLevelWithOnOff` handler**, that handler must switch the power as well. Your `on` and `off` handlers are not called.
- **With only a `moveToLevel` handler**, that handler gets the level. From Homebridge v2.6.0, your `on` or `off` handler is then called to switch the power.

## Typed State Interfaces (ClusterStateMap)

`ClusterStateMap` provides typed state interfaces for all known clusters. When you use `updateAccessoryState()` or `getAccessoryState()` with a known cluster name, TypeScript provides autocomplete for valid attribute names:

```typescript
// TypeScript knows { onOff: boolean } is valid
await api.matter?.updateAccessoryState(uuid, 'onOff', { onOff: true })

// Return type is Partial<LevelControlState> | undefined
const state = await api.matter?.getAccessoryState(uuid, 'levelControl')
state?.currentLevel // number
```

**Key clusters with typed state:**

| Cluster | Typed Attributes |
|---------|-----------------|
| `onOff` | `onOff` |
| `levelControl` | `currentLevel`, `minLevel`, `maxLevel`, `onLevel`, ... |
| `colorControl` | `colorMode`, `currentHue`, `currentSaturation`, `currentX`, `currentY`, `colorTemperatureMireds`, ... |
| `doorLock` | `lockState`, `lockType`, `actuatorEnabled`, ... |
| `thermostat` | `localTemperature`, `systemMode`, `occupiedHeatingSetpoint`, `occupiedCoolingSetpoint`, ... |
| `fanControl` | `fanMode`, `fanModeSequence`, `percentSetting`, `percentCurrent` |
| `switch` | `currentPosition`, `numberOfPositions` |
| `rvcOperationalState` | `operationalState`, `operationalStateList` |

## Common Attribute Value Types

| Type        | Range/Format              | Common Uses                          | Notes                                    |
|-------------|---------------------------|--------------------------------------|------------------------------------------|
| Boolean     | `true`, `false`           | Power states, binary sensors         | Simple on/off values                     |
| Uint8       | 0-254                     | Brightness, hue, saturation          | 0 often reserved, 254 = 100%             |
| Uint16      | 0-65279                   | Color XY values                      | x = value / 65536                        |
| Enum        | Varies                    | Modes, states                        | Use `api.matter?.types` for type safety   |
| Temperature | Hundredths of degrees C   | Thermostat, temperature sensors      | 2500 = 25.00°C                           |
| Percentage  | Varies by cluster         | Humidity, blinds, battery, fans      | Hundredths (0-10000) for humidity and window covering; half-percent (0-200) for battery `batPercentRemaining`; 0-100 for fan `percentSetting`; 0-254 for level |
| Mireds      | 147-454                   | Color temperature                    | Reciprocal megakelvin: 1000000 / kelvin  |

### Benefits of Using Types

#### Type Safety

```typescript
// ✅ GOOD: Type-safe enum value
api.matter?.updateAccessoryState(
  uuid,
  api.matter?.clusterNames.Thermostat,
  { systemMode: api.matter?.types.Thermostat.SystemMode.Heat }
)

// ❌ BAD: Magic number (unclear what it means)
api.matter?.updateAccessoryState(
  uuid,
  api.matter?.clusterNames.Thermostat,
  { systemMode: 4 }
)
```

#### Autocomplete Support

When you type `api.matter?.types.FanControl.FanMode.`, your IDE will show all available options:
- `Off`
- `Low`
- `Medium`
- `High`
- `On`
- `Auto`
- `Smart`

#### Self-Documenting Code

```typescript
// Clear and understandable
clusters: {
  fanControl: {
    fanMode: api.matter?.types.FanControl.FanMode.Auto,
    fanModeSequence: api.matter?.types.FanControl.FanModeSequence.OffLowMedHighAuto
  }
}

// vs unclear
clusters: {
  fanControl: {
    fanMode: 5,
    fanModeSequence: 2
  }
}
```
