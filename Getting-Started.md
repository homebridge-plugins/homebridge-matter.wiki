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

    // Optional: Persistent context storage
    context: {
      deviceId: 'my-device-123',
    },

    // State: Initial values for all cluster attributes
    // These values are only used when the accessory is first created
    // After that, Homebridge automatically persists and restores state across restarts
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

### Window Coverings
```typescript
matter.deviceTypes.WindowCovering
```

### Appliances
```typescript
matter.deviceTypes.RoboticVacuumCleaner
```

### Other
```typescript
matter.deviceTypes.Pump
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

In your platform plugin, register only **new** accessories. Cached accessories are automatically re-registered:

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
      // Discover devices from your API/network
      const newAccessories = this.discoverNewAccessories()

      // Register ONLY new accessories (cached ones are automatically restored)
      if (newAccessories.length > 0) {
        await this.matter.registerPlatformAccessories(PLUGIN_NAME, PLATFORM_NAME, newAccessories)
      }
    })
  }

  configureAccessory(accessory: PlatformAccessory) {
    // Required by DynamicPlatformPlugin interface (for HAP accessories)
    // Not used for Matter accessories
  }

  configureMatterAccessory(accessory: MatterAccessory) {
    // Called for each cached Matter accessory on startup
    // Re-attach handlers here, accessory is automatically re-registered
    this.matterAccessories.set(accessory.UUID, accessory)

    // Re-attach handlers based on accessory.context data
    // (See examples below)
  }

  private discoverNewAccessories(): MatterAccessory[] {
    // Discover devices from your API/network
    const allDevices = this.discoverDevices()

    // Only return devices that aren't already cached
    return allDevices
      .filter(device => !this.matterAccessories.has(this.generateUUID(device)))
      .map(device => this.createAccessory(device))
  }
}
```

### How It Works

- **Cached accessories**: On restart, Homebridge restores previously registered accessories from cache and calls `configureMatterAccessory()` on your plugin for each one. Use this callback to collect the restored accessories (e.g. store them in an array) so your plugin can reference them later. Keep this callback fast — avoid setting up event handlers here. Instead, re-attach handlers in the `didFinishLaunching` event, once all cached accessories have been restored.
- **New accessories**: Call `registerPlatformAccessories()` to register accessories for the first time. This is only needed once — after registration, they'll be cached and restored automatically on future restarts.
- **Same pattern as HAP**: Matter accessory lifecycle mirrors HAP exactly — `configureMatterAccessory()` works just like `configureAccessory()` for cached accessories, and `registerPlatformAccessories()` works the same way for new ones.  
