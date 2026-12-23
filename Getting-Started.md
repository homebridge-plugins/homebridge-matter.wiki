## Getting Started

> [!NOTE]
> The examples on this page assume `api.matter` is available — i.e. your platform has already gated on `api.isMatterEnabled()` (see [Working with `api.matter`](Core-Concepts#working-with-apimatter)). The non-null assertion `api.matter!` reflects that guard.

Every Matter device registration follows this pattern:

```typescript
import type { API } from 'homebridge'

export function registerMyDevice(api: API) {
  const matter = api.matter! // safe: gated by isMatterEnabled in the platform
  const accessory = {
    // Identity
    UUID: matter.uuid.generate('unique-device-id'),
    displayName: 'My Device',
    deviceType: matter.deviceTypes.OnOffLight,
    serialNumber: 'DEVICE-001',
    manufacturer: 'My Company',
    model: 'Model v1',

    // Persistent context storage - required, use {} if you have nothing to store
    context: {
      deviceId: 'my-device-123',
    },

    // State: Initial values for all cluster attributes
    // These values are only used when the accessory is first created
    // After that, Homebridge automatically persists and restores state across restarts
    // (from v2.5.1, a value you declare differently from last time is used)
    clusters: {
      onOff: {
        onOff: false, // Initial state (only used on first creation)
      },
    },

    // Handlers: Respond to commands from Home app
    // Handler method names and argument types are automatically inferred via ClusterHandlerMap
    handlers: {
      onOff: {
        on: async () => {
          // Control your physical device
        },
        off: async () => {
          // Control your physical device
        },
      },
    },
  }

  return [accessory]
}
```

## Device Identity

Every accessory needs a unique identification:

```typescript
const matter = api.matter! // see "Working with api.matter"
{
  UUID: matter.uuid.generate('unique-id'),       // Must be unique per device
  displayName: 'Living Room Light',              // Name shown in Home app
  deviceType: matter.deviceTypes.OnOffLight,     // Matter device type
  serialNumber: 'LIGHT-001',                     // Unique serial number
  manufacturer: 'My Company',                    // Manufacturer name
  model: 'Smart Light v1',                       // Model identifier
}
```

**Length limits**: Matter allows at most **32 bytes** for `displayName`, `serialNumber`, `manufacturer` and `model`. Plain letters and numbers are one byte each, but a letter like `é` is two, and an emoji is four or more. From Homebridge v2.5.0, a longer value on a bridged accessory is shortened to fit, and the log says which property was cut, for example:

```
Matter accessory "Living Room Light": model is longer than the 32 bytes Matter allows, so it has been shortened to "..."
```

Before v2.5.0, the accessory failed to register with a constraint error naming the Matter attribute (such as `productName`) rather than your property. Keep these values short so nothing is cut.

## Available Device Types

Access all Matter device types via `api.matter?.deviceTypes` (or the captured `matter.deviceTypes`):

```typescript
// Common examples
matter.deviceTypes.OnOffLight
matter.deviceTypes.DimmableLight
matter.deviceTypes.TemperatureSensor
matter.deviceTypes.Thermostat
matter.deviceTypes.DoorLock
// ... see full list below
```

<details>
<summary><strong>Click to see all available device types</strong></summary>

### Lighting
```typescript
matter.deviceTypes.OnOffLight
matter.deviceTypes.DimmableLight
matter.deviceTypes.ColorTemperatureLight
matter.deviceTypes.ExtendedColorLight
```

### Switches & Outlets
```typescript
matter.deviceTypes.OnOffSwitch
matter.deviceTypes.OnOffOutlet
matter.deviceTypes.DimmableOutlet
matter.deviceTypes.GenericSwitch  // Stateless remote / button (Homebridge ≥ 2.0.0)
```

### Sensors
```typescript
matter.deviceTypes.AirQualitySensor
matter.deviceTypes.TemperatureSensor
matter.deviceTypes.HumiditySensor
matter.deviceTypes.LightSensor
matter.deviceTypes.MotionSensor
matter.deviceTypes.ContactSensor
matter.deviceTypes.LeakSensor
matter.deviceTypes.SmokeSensor
matter.deviceTypes.ElectricalSensor  // Power and energy readings (Homebridge ≥ 2.2.0)
```

### HVAC
```typescript
matter.deviceTypes.Thermostat
matter.deviceTypes.Fan
matter.deviceTypes.RoomAirConditioner
```

### Security
```typescript
matter.deviceTypes.DoorLock
```

### Window Coverings and Closures
```typescript
matter.deviceTypes.WindowCovering
matter.deviceTypes.Closure  // Garage doors, gates (Homebridge ≥ 2.3.0)
```

### Robotic
```typescript
matter.deviceTypes.RoboticVacuumCleaner
```

### Media (Homebridge ≥ 2.3.0)
```typescript
matter.deviceTypes.MediaPlayer
matter.deviceTypes.Speaker
```

### Energy (Homebridge ≥ 2.5.0)
```typescript
matter.deviceTypes.WaterHeater
matter.deviceTypes.EnergyEvse
matter.deviceTypes.SolarPower
matter.deviceTypes.BatteryStorage
matter.deviceTypes.ElectricalMeter
matter.deviceTypes.ElectricalUtilityMeter
matter.deviceTypes.ElectricalEnergyTariff
matter.deviceTypes.PowerSource           // Used as a part of a composed device
matter.deviceTypes.DeviceEnergyManagement  // Used as a part of a composed device
```

### Other
```typescript
matter.deviceTypes.Pump
matter.deviceTypes.WaterValve
matter.deviceTypes.BridgedNode  // Parent for composed devices - see Custom Devices
```

</details>

## Persistent Context Storage

Store custom data that persists across Homebridge restarts:

```typescript
{
  context: {
    deviceId: 'my-light-123',
    lastKnownState: true,
    customData: { /* anything */ }
  },
}

// Access later:
const deviceId = accessory.context.deviceId
```

## Cluster Configuration

Define initial state for all clusters your device supports. Known cluster names (like `onOff`, `levelControl`, `colorControl`) provide **typed autocomplete** for both attribute names and values via `ClusterStateMap`:

```typescript
clusters: {
  onOff: {
    onOff: false,  // Boolean: true = on, false = off — autocomplete available!
  },
  levelControl: {
    currentLevel: 127,  // Number: 1-254 (127 = 50%)
    minLevel: 1,        // Minimum brightness
    maxLevel: 254,      // Maximum brightness
  },
}
```

### Important Notes About State Persistence

- These values are **initial/default values only** - used when the accessory is first created
- Once created, Homebridge **automatically persists** all state changes
- On restart, Homebridge **restores the last known state**, not these initial values
- Exception, from Homebridge v2.5.1: a value you declare differently from the last time you registered the accessory is treated as a new setting, and is used. For example, change `maxLevel` from 254 to 200 and a restored light gets 200
- State persists across Homebridge restarts, updates, and system reboots
- This works the same way as HAP - you don't need to manually save/restore state

**Example lifecycle:**
1. First run: Accessory created with `onOff: false` (your initial value)
2. User turns light on in Home app → state becomes `onOff: true`
3. Homebridge restarts → state is still `onOff: true` (persisted)
4. Not reset to `onOff: false` (initial values are ignored after first creation)

## Complete Example: Simple On/Off Light

Here's a complete working example that connects to a hypothetical HTTP-based smart light:

```typescript
import type { API } from 'homebridge'

import axios from 'axios'

export function registerLight(api: API, deviceId: string, ipAddress: string) {
  const matter = api.matter! // safe: gated by isMatterEnabled in the platform
  const accessory = {
    // Identity
    UUID: matter.uuid.generate(`http-light-${deviceId}`),
    displayName: `Light ${deviceId}`,
    deviceType: matter.deviceTypes.OnOffLight,
    serialNumber: `HTTP-${deviceId}`,
    manufacturer: 'Generic HTTP',
    model: 'v1.0',

    // Context: Store device information
    context: {
      deviceId,
      ipAddress,
    },

    // Initial state (only used on first creation)
    clusters: {
      onOff: {
        onOff: false,
      },
    },

    // Handlers: Control the physical device
    handlers: {
      onOff: {
        on: async () => {
          // Turn on the physical light
          await axios.post(`http://${ipAddress}/api/light`, {
            state: 'on',
          })
          // Homebridge automatically updates Matter state to onOff: true
        },
        off: async () => {
          // Turn off the physical light
          await axios.post(`http://${ipAddress}/api/light`, {
            state: 'off',
          })
          // Homebridge automatically updates Matter state to onOff: false
        },
      },
    },
  }

  return [accessory]
}
```

## Registering Your Device

In your platform plugin, register **every** accessory on every start - new ones and the ones restored from the cache:

```typescript
import type { API, DynamicPlatformPlugin, Logger, MatterAccessory, MatterAPI, PlatformAccessory, PlatformConfig } from 'homebridge'

export class MyPlatform implements DynamicPlatformPlugin {
  private matterAccessories: Map<string, MatterAccessory> = new Map()
  private readonly matter!: MatterAPI // assigned after isMatterEnabled gate

  constructor(
    public readonly log: Logger,
    public readonly config: PlatformConfig,
    public readonly api: API,
  ) {
    if (!this.api.isMatterEnabled?.()) {
      this.log.warn('Matter is not enabled in Homebridge — plugin disabled.')
      return
    }
    this.matter = this.api.matter! // safe past the guard above

    this.api.on('didFinishLaunching', async () => {
      // Always catch errors here: a failed promise that nobody catches stops Homebridge
      try {
        // Build an accessory, with its handlers, for every device - cached or not
        const accessories = this.discoverDevices().map(device => this.createAccessory(device))

        // Register them all, every start
        await this.matter.registerPlatformAccessories(PLUGIN_NAME, PLATFORM_NAME, accessories)

        // Restored accessories keep their cached state - bring them up to date now
        for (const accessory of accessories) {
          if (this.matterAccessories.has(accessory.UUID)) {
            await this.refreshState(accessory)
          }
        }
      } catch (error) {
        this.log.error('Could not register the Matter accessories:', error)
      }
    })
  }

  configureAccessory(accessory: PlatformAccessory) {
    // Required by DynamicPlatformPlugin interface (for HAP accessories)
    // Not used for Matter accessories
  }

  configureMatterAccessory(accessory: MatterAccessory) {
    // Called for each cached Matter accessory on startup - keep a reference.
    // The accessory has no handlers yet: they come with the registration above.
    this.matterAccessories.set(accessory.UUID, accessory)
  }

  private async refreshState(accessory: MatterAccessory): Promise<void> {
    // Read the device's current state and pass it on, for example:
    // await this.matter.updateAccessoryState(accessory.UUID, 'onOff', { onOff: await this.readPower(accessory) })
  }
}
```

### How It Works

- **Cached accessories**: On restart, Homebridge restores previously registered accessories from cache and calls `configureMatterAccessory()` on your plugin for each one. Use this callback to collect the restored accessories (e.g. store them in a map) so your plugin can reference them later. Keep this callback fast — avoid setting up event handlers here.
- **Register every accessory, every start**: Call `registerPlatformAccessories()` in `didFinishLaunching` for every accessory, including the restored ones. Handlers are functions and cannot be cached, so until a restored accessory is registered again, commands do not reach your plugin. From Homebridge v2.5.1 most commands still change the state shown in the Home app, so the app and the real device can disagree (door locks fail the command instead).
- **Restored state is kept**: A restored accessory keeps its cached state. The `clusters` you pass are the starting state for a **new** accessory only. Exception, from Homebridge v2.5.1: a value you declare differently from the last time you registered the accessory is treated as a new setting, and is used. To set the current state of a restored accessory, call `updateAccessoryState()` once the `registerPlatformAccessories()` promise resolves.
- **Different from HAP**: In HAP, a restored accessory is ready as soon as `configureAccessory()` has run, and you only register new ones. In Matter, `configureMatterAccessory()` only hands you the cached accessory - registering it again is what brings it back to life.  
