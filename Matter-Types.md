## Matter Types

Homebridge provides access to all Matter.js cluster types via `api.matter.types`. This gives you type-safe access to enums, types, and constants.

### Accessing Types

Matter types are available directly on the API - no imports needed:

```typescript
// Use types with cluster names for type-safe updates
api.matter.updateAccessoryState(
  uuid,
  api.matter.clusterNames.FanControl,
  { fanMode: api.matter.types.FanControl.FanMode.High }
)

// Everything is under api.matter
api.matter.updateAccessoryState(
  uuid,
  api.matter.clusterNames.Thermostat,
  { systemMode: api.matter.types.Thermostat.SystemMode.Heat }
)
```

**Consistent API Pattern**:
- `api.matter.deviceTypes.*` - Device type definitions
- `api.matter.clusterNames.*` - Cluster name constants (strings)
- `api.matter.types.*` - Matter.js type definitions and enums
- All accessible from `api.matter` - no separate imports required

### Discovering Available Values

Three ways to discover enum values:

1. **TypeScript Autocomplete**: Type `api.matter.types.FanControl.` and see suggestions
2. **Matter.js Reference**: https://github.com/project-chip/matter.js
3. **Matter Specification**: https://csa-iot.org/developer-resource/specifications-download-request/

### All Available Clusters

Matter types provide access to ALL 130+ Matter clusters:

```typescript
api.matter.types.FanControl
api.matter.types.Thermostat
api.matter.types.DoorLock
api.matter.types.ColorControl
api.matter.types.WindowCovering
api.matter.types.SmokeCoAlarm
api.matter.types.OccupancySensing
api.matter.types.TemperatureMeasurement
// ... and 120+ more!
```

### Common Type Examples

#### DoorLock

```typescript
// Lock states
api.matter.types.DoorLock.LockState.Locked
api.matter.types.DoorLock.LockState.Unlocked
api.matter.types.DoorLock.LockState.Unlatched

// Lock types
api.matter.types.DoorLock.LockType.DeadBolt
api.matter.types.DoorLock.LockType.Magnetic
api.matter.types.DoorLock.LockType.Latch
```

#### FanControl

```typescript
// Fan modes
api.matter.types.FanControl.FanMode.Off
api.matter.types.FanControl.FanMode.Low
api.matter.types.FanControl.FanMode.Medium
api.matter.types.FanControl.FanMode.High
api.matter.types.FanControl.FanMode.Auto

// Fan mode sequences
api.matter.types.FanControl.FanModeSequence.OffLowHigh
api.matter.types.FanControl.FanModeSequence.OffLowMedHigh
api.matter.types.FanControl.FanModeSequence.OffHigh
```

#### Thermostat

```typescript
// System modes
api.matter.types.Thermostat.SystemMode.Off
api.matter.types.Thermostat.SystemMode.Heat
api.matter.types.Thermostat.SystemMode.Cool
api.matter.types.Thermostat.SystemMode.Auto

// Running modes
api.matter.types.Thermostat.ThermostatRunningMode.Off
api.matter.types.Thermostat.ThermostatRunningMode.Heat
api.matter.types.Thermostat.ThermostatRunningMode.Cool
```

#### ColorControl

```typescript
//Colour modes
api.matter.types.ColorControl.ColorMode.CurrentHueAndCurrentSaturation
api.matter.types.ColorControl.ColorMode.CurrentXAndCurrentY
api.matter.types.ColorControl.ColorMode.ColorTemperatureMireds
```

#### Robotic Vacuum

```typescript
// Run mode tags
api.matter.types.RvcRunMode.ModeTag.Idle
api.matter.types.RvcRunMode.ModeTag.Cleaning
api.matter.types.RvcRunMode.ModeTag.Mapping

// Clean mode tags
api.matter.types.RvcCleanMode.ModeTag.Vacuum
api.matter.types.RvcCleanMode.ModeTag.Mop
api.matter.types.RvcCleanMode.ModeTag.VacuumAndMop

// Operational states
api.matter.types.RvcOperationalState.OperationalState.Stopped
api.matter.types.RvcOperationalState.OperationalState.Running
api.matter.types.RvcOperationalState.OperationalState.Paused
api.matter.types.RvcOperationalState.OperationalState.SeekingCharger
api.matter.types.RvcOperationalState.OperationalState.Charging
api.matter.types.RvcOperationalState.OperationalState.Docked
```

## Common Attribute Value Types

| Type        | Range/Format              | Common Uses                          | Notes                                    |
|-------------|---------------------------|--------------------------------------|------------------------------------------|
| Boolean     | `true`, `false`           | Power states, binary sensors         | Simple on/off values                     |
| Uint8       | 0-254                     | Brightness, hue, saturation          | 0 often reserved, 254 = 100%             |
| Uint16      | 0-65535                   | Color XY values, extended ranges     | Full 16-bit range                        |
| Enum        | Varies                    | Modes, states                        | Use `api.matter.types` for type safety   |
| Temperature | Hundredths of degrees C   | Thermostat, temperature sensors      | 2500 = 25.00°C                           |
| Percentage  | 0-100 or 0-254            | Sensors (0-100), Controls (0-254)    | Check device spec for range              |
| Mireds      | 147-454                   | Color temperature                    | Reciprocal megakelvin: 1000000 / kelvin  |

### Benefits of Using Types

#### Type Safety

```typescript
// ✅ GOOD: Type-safe enum value
api.matter.updateAccessoryState(
  uuid,
  api.matter.clusterNames.Thermostat,
  { systemMode: api.matter.types.Thermostat.SystemMode.Heat }
)

// ❌ BAD: Magic number (unclear what it means)
api.matter.updateAccessoryState(
  uuid,
  api.matter.clusterNames.Thermostat,
  { systemMode: 4 }
)
```

#### Autocomplete Support

When you type `api.matter.types.FanControl.FanMode.`, your IDE will show all available options:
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
    fanMode: api.matter.types.FanControl.FanMode.Auto,
    fanModeSequence: api.matter.types.FanControl.FanModeSequence.OffLowMedHigh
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

## Next Steps

- See [Value Conversions](Value-Conversions) for converting between Matter values and standard units
- Check [API Reference](API-Reference) for complete type information
- Review device-specific examples in the [Device Reference](Devices-Lighting)
