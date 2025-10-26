## API Reference

Complete reference for all Matter API methods and properties available in Homebridge.

### Platform API Methods

#### `api.isMatterAvailable(): boolean`

Check if Matter is available in the current version of Homebridge.

**Returns:** `true` if Homebridge version is >= 2.0.0-alpha.0

**Usage:**
```typescript
if (api.isMatterAvailable()) {
  log.info('Matter is available in this Homebridge version')
} else {
  log.warn('Matter requires Homebridge >= 2.0.0-alpha.0')
}
```

**When to use:**
- Plugin compatibility checks
- Conditional feature loading
- Version-specific functionality

#### `api.isMatterEnabled(): boolean`

Check if Matter is enabled for this bridge instance.

**Returns:** `true` if Matter is enabled in the bridge configuration

**Configuration:**
- For main bridge: Set `bridge.matter = true` in config.json
- For child bridge: Set `_bridge.matter = true` in platform config

**Usage:**
```typescript
if (api.isMatterEnabled()) {
  // Register Matter accessories
  api.matter.registerPlatformAccessories(PLUGIN_NAME, PLATFORM_NAME, accessories)
} else {
  log.info('Matter is not enabled for this bridge')
}
```

**When to use:**
- Runtime checks before registering Matter accessories
- Conditional accessory registration
- User feedback about Matter status

### Matter Accessory Event Types

#### `MatterAccessoryEventTypes`

Event constants for Matter accessory lifecycle events (external accessories only).

**Type:** `enum`

**Available Events:**
- `READY` - Matter server is running and accessory is available on the network
- `COMMISSIONED` - A controller has paired with the accessory
- `DECOMMISSIONED` - A controller has unpaired from the accessory

**Usage:**
```typescript
import { MatterAccessoryEventTypes } from 'homebridge'

// Listen for ready event
accessory._eventEmitter?.on(MatterAccessoryEventTypes.READY, (port: number) => {
  log.info(`Accessory ready on port ${port}`)
})

// Listen for commissioning events
accessory._eventEmitter?.on(MatterAccessoryEventTypes.COMMISSIONED, () => {
  log.info('Accessory paired')
})

accessory._eventEmitter?.on(MatterAccessoryEventTypes.DECOMMISSIONED, () => {
  log.warn('Accessory unpaired')
})
```

**HAP Equivalents:**
- `READY` → `AccessoryEventTypes.ADVERTISED`
- `COMMISSIONED` → `AccessoryEventTypes.PAIRED`
- `DECOMMISSIONED` → `AccessoryEventTypes.UNPAIRED`

**Important:**
- Only available for accessories published via `api.matter.publishExternalAccessories()`
- Not available for accessories registered via `api.matter.registerPlatformAccessories()`
- The `_eventEmitter` property is undefined for non-external accessories

**See:** [External Accessory Lifecycle](Appliances#external-accessory-lifecycle) for complete examples

---

### Matter API Properties

All properties are accessed via `api.matter.*`

#### `api.matter.uuid`

UUID generator for creating unique accessory identifiers (alias of `api.hap.uuid`).

**Type:** `HAP['uuid']`

**Methods:**
- `generate(data: string): string` - Generate deterministic UUID from string
- `isValid(uuid: string): boolean` - Validate UUID format

**Usage:**
```typescript
const uuid = api.matter.uuid.generate('my-light-123')
// Output: 'XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX'

if (api.matter.uuid.isValid(uuid)) {
  // UUID is valid
}
```

**Important:**
- UUIDs must be deterministic (same input = same output)
- Use unique identifiers (device ID, MAC address, etc.)
- UUIDs persist across restarts for state restoration

#### `api.matter.deviceTypes`

Available Matter device types for creating accessories.

**Type:** `typeof deviceTypes` (from Matter.js)

**Common Device Types:**
- Lighting: `OnOffLight`, `DimmableLight`, `ColorTemperatureLight`, `ExtendedColorLight`
- Switches & Outlets: `OnOffSwitch`, `OnOffOutlet`
- Sensors: `ContactSensor`, `TemperatureSensor`, `HumiditySensor`, `OccupancySensor`, etc.
- HVAC: `Thermostat`, `Fan`
- Closure: `DoorLock`, `WindowCovering`
- Robotic: `RoboticVacuumCleaner`

**Usage:**
```typescript
const accessory = {
  uuid: api.matter.uuid.generate('my-light'),
  displayName: 'Living Room Light',
  deviceType: api.matter.deviceTypes.DimmableLight,
  // ...
}
```

**See:** [Getting Started](Getting-Started#available-device-types) for complete list

#### `api.matter.clusters`

Direct access to Matter.js cluster definitions for advanced use cases.

**Type:** `typeof clusters` (from Matter.js)

**Usage:**
```typescript
// Access cluster attributes programmatically
const onOffAttrs = api.matter.clusters.OnOffCluster.attributes
console.log(Object.keys(onOffAttrs))
// Output: ['onOff', 'clusterRevision', 'featureMap', ...]

// Check if cluster supports specific features
const levelControlFeatures = api.matter.clusters.LevelControlCluster.features
```

**When to use:**
- Advanced cluster introspection
- Dynamic attribute discovery
- Custom cluster implementations

**Note:** Most plugins should use the higher-level APIs instead.

#### `api.matter.clusterNames`

Cluster name constants for type safety and autocomplete with state methods.

**Type:** `typeof clusterNames`

**Available Names:**
- `OnOff`, `LevelControl`, `ColorControl`
- `DoorLock`, `WindowCovering`
- `Thermostat`, `FanControl`
- `TemperatureMeasurement`, `RelativeHumidityMeasurement`
- And many more...

**Usage:**
```typescript
// Type-safe cluster references
api.matter.updateAccessoryState(
  uuid,
  api.matter.clusterNames.OnOff, // Autocomplete available!
  { onOff: true }
)

const state = api.matter.getAccessoryState(
  uuid,
  api.matter.clusterNames.LevelControl
)
```

**Benefits:**
- Autocomplete in IDEs
- Compile-time error checking
- Prevents typos in cluster names

**See:** [State Management](State-Management#available-cluster-names) for complete list

#### `api.matter.types`

Type-safe enum values for cluster attributes (modes, states, etc.).

**Type:** `typeof MatterTypes` (from Homebridge)

**Common Types:**
- `DoorLock.LockState` - Lock states (Locked, Unlocked, etc.)
- `DoorLock.LockType` - Lock types (DeadBolt, Magnetic, etc.)
- `FanControl.FanMode` - Fan modes (Off, Low, Medium, High, Auto, etc.)
- `FanControl.FanModeSequence` - Supported mode sequences
- `Thermostat.SystemMode` - HVAC modes (Off, Heat, Cool, Auto, etc.)
- `ColorControl.ColorMode` - Color modes (HS, XY, ColorTemperature)
- `RvcRunMode.ModeTag` - Vacuum run mode tags (Idle, Cleaning, Mapping)
- `RvcCleanMode.ModeTag` - Vacuum clean mode tags (Vacuum, Mop)
- `RvcOperationalState.OperationalState` - Vacuum states (Stopped, Running, Docked, etc.)

**Usage:**
```typescript
// Door lock states
clusters: {
  doorLock: {
    lockState: api.matter.types.DoorLock.LockState.Unlocked,
    lockType: api.matter.types.DoorLock.LockType.DeadBolt
  }
}

// Fan modes
clusters: {
  fanControl: {
    fanMode: api.matter.types.FanControl.FanMode.Auto,
    fanModeSequence: api.matter.types.FanControl.FanModeSequence.OffLowMedHigh
  }
}

// Color modes
clusters: {
  colorControl: {
    colorMode: api.matter.types.ColorControl.ColorMode.ColorTemperatureMireds
  }
}
```

**Benefits:**
- Type safety prevents invalid values
- IDE autocomplete shows available options
- Self-documenting code
- Compile-time validation

**See:** [Matter Types](Matter-Types) for detailed examples

### Matter API Methods

#### `api.matter.registerPlatformAccessories()`

Register Matter accessories with the platform (standard registration method).

**Signature:**
```typescript
registerPlatformAccessories(
  pluginIdentifier: string,
  platformName: string,
  accessories: MatterAccessory[]
): void
```

**Parameters:**
- `pluginIdentifier` - Plugin identifier (e.g., `'homebridge-example'`)
- `platformName` - Platform name (e.g., `'ExamplePlatform'`)
- `accessories` - Array of Matter accessories to register

**Usage:**
```typescript
const PLUGIN_NAME = 'homebridge-example'
const PLATFORM_NAME = 'ExamplePlatform'

const accessories = [
  {
    uuid: api.matter.uuid.generate('my-light'),
    displayName: 'Living Room Light',
    deviceType: api.matter.deviceTypes.OnOffLight,
    // ...
  }
]

api.matter.registerPlatformAccessories(PLUGIN_NAME, PLATFORM_NAME, accessories)
```

**When to use:**
- Standard accessory registration
- Multiple accessories on shared bridge
- Most common use case

**See also:** `publishExternalAccessories()` for isolated accessories

#### `api.matter.unregisterPlatformAccessories()`

Unregister Matter accessories by UUID.

**Signature:**
```typescript
unregisterPlatformAccessories(
  pluginIdentifier: string,
  platformName: string,
  accessories: MatterAccessory[]
): void
```

**Parameters:**
- `pluginIdentifier` - Plugin identifier
- `platformName` - Platform name
- `accessories` - Array of accessories to unregister (only `uuid` is required)

**Usage:**
```typescript
// Unregister accessories
const accessoriesToRemove = [
  { uuid: 'XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX' }
]

api.matter.unregisterPlatformAccessories(
  PLUGIN_NAME,
  PLATFORM_NAME,
  accessoriesToRemove
)
```

**When to use:**
- Removing accessories from Homebridge
- Cleanup during plugin shutdown
- User-initiated accessory removal

#### `api.matter.publishExternalAccessories()`

Publish accessories on dedicated Matter bridges (isolated from other accessories).

**Signature:**
```typescript
publishExternalAccessories(
  pluginIdentifier: string,
  accessories: MatterAccessory[]
): void
```

**Parameters:**
- `pluginIdentifier` - Plugin identifier
- `accessories` - Array of accessories to publish externally

**Usage:**
```typescript
const accessories = [
  {
    uuid: api.matter.uuid.generate('robot-vacuum'),
    displayName: 'Robot Vacuum',
    deviceType: api.matter.deviceTypes.RoboticVacuumCleaner,
    // ...
  }
]

// Publish on dedicated bridge
api.matter.publishExternalAccessories(PLUGIN_NAME, accessories)
```

**When to use:**
- Robotic Vacuum Cleaners (required by Apple Home)
- Cameras and video doorbells
- Devices requiring isolation
- Testing single accessories

**Behavior:**
- Each accessory gets its own Matter server instance
- Separate port allocation (e.g., 5541, 5542, etc.)
- Independent QR codes for commissioning
- Complete isolation from other accessories

**Similar to:** HAP's `api.publishExternalAccessories()`

**Lifecycle Events:**

When using `publishExternalAccessories()`, accessories have a `_eventEmitter` property that emits lifecycle events. This allows plugins to know when accessories are ready for state updates and device integration.

**Available Events** (via `MatterAccessoryEventTypes`):
- `READY` - Emitted when Matter server is running and accessory is available on network
- `COMMISSIONED` - Emitted when a controller pairs with the accessory
- `DECOMMISSIONED` - Emitted when a controller unpairs from the accessory

**Usage:**
```typescript
import { MatterAccessoryEventTypes } from 'homebridge'

const accessory = {
  uuid: api.matter.uuid.generate('robot-vacuum'),
  displayName: 'Robot Vacuum',
  deviceType: api.matter.deviceTypes.RoboticVacuumCleaner,
  // ...
}

// Publish externally
api.matter.publishExternalAccessories(PLUGIN_NAME, [accessory])

// Listen for when accessory is ready
accessory._eventEmitter?.on(MatterAccessoryEventTypes.READY, (port: number) => {
  log.info(`Accessory ready on port ${port}`)
  // NOW safe to start device polling, webhooks, state updates, etc.
})

// Listen for commissioning events (optional)
accessory._eventEmitter?.on(MatterAccessoryEventTypes.COMMISSIONED, () => {
  log.info('Accessory paired with a controller')
})

accessory._eventEmitter?.on(MatterAccessoryEventTypes.DECOMMISSIONED, () => {
  log.warn('Accessory unpaired from controller')
})
```

**Important Notes:**
- Event emitter is only available for **external accessories**
- For `registerPlatformAccessories()`, `_eventEmitter` is `undefined`
- The `READY` event is equivalent to HAP's `ADVERTISED` event
- Wait for `READY` before making state updates or starting device integration

**See:** [Robotic Vacuum Example](Appliances#robotic-vacuum-cleaner) for complete implementation

#### `api.matter.updateAccessoryState()`

Update accessory cluster state when device changes externally (Flow B).

**Signature:**
```typescript
updateAccessoryState(
  uuid: string,
  cluster: string,
  attributes: Record<string, any>,
  partId?: string
): void
```

**Parameters:**
- `uuid` - Accessory UUID
- `cluster` - Cluster name (use `api.matter.clusterNames.*`)
- `attributes` - Attributes to update (key-value pairs)
- `partId` - (Optional) Part ID for composed devices with multiple endpoints

**Usage:**
```typescript
// Device turned on via native app
api.matter.updateAccessoryState(
  uuid,
  api.matter.clusterNames.OnOff,
  { onOff: true }
)

// Brightness changed via physical button
api.matter.updateAccessoryState(
  uuid,
  api.matter.clusterNames.LevelControl,
  { currentLevel: 200 }
)

// Update multiple attributes at once
api.matter.updateAccessoryState(
  uuid,
  api.matter.clusterNames.ColorControl,
  {
    colorMode: api.matter.types.ColorControl.ColorMode.ColorTemperatureMireds,
    colorTemperatureMireds: 250
  }
)

// Update a specific part in a composed device (e.g., outlet 2 in a power strip)
api.matter.updateAccessoryState(
  uuid,
  api.matter.clusterNames.OnOff,
  { onOff: true },
  'outlet-2' // Part ID
)
```

**IMPORTANT:**
- ❌ **DO NOT** use inside handlers (state updates automatically)
- ✅ **DO** use for external changes (webhooks, polling, events)

**When to use:**
- Native app controls
- Physical button presses
- Webhook notifications
- Polling results
- MQTT/WebSocket messages

**See:** [Core Concepts](Core-Concepts#flow-b-physical-device--home-app-manual) for more details

#### `api.matter.getAccessoryState()`

Get the current cluster state from a Matter accessory.

**Signature:**
```typescript
getAccessoryState(
  uuid: string,
  cluster: string,
  partId?: string
): Record<string, any> | undefined
```

**Parameters:**
- `uuid` - Accessory UUID
- `cluster` - Cluster name (use `api.matter.clusterNames.*`)
- `partId` - (Optional) Part ID for composed devices with multiple endpoints

**Returns:**
- Object with current attribute values, or `undefined` if not found

**Usage:**
```typescript
// Read OnOff state
const state = api.matter.getAccessoryState(uuid, api.matter.clusterNames.OnOff)
if (state?.onOff) {
  log.info('Light is currently on')
}

// Read level control state
const levelState = api.matter.getAccessoryState(
  uuid,
  api.matter.clusterNames.LevelControl
)
log.info(`Current brightness: ${levelState?.currentLevel}`)

// Check color mode
const colorState = api.matter.getAccessoryState(
  uuid,
  api.matter.clusterNames.ColorControl
)
if (colorState?.colorMode === api.matter.types.ColorControl.ColorMode.ColorTemperatureMireds) {
  log.info(`Color temp: ${colorState.colorTemperatureMireds} mireds`)
}

// Read state from a specific part in a composed device (e.g., outlet 2 in a power strip)
const outlet2State = api.matter.getAccessoryState(
  uuid,
  api.matter.clusterNames.OnOff,
  'outlet-2' // Part ID
)
if (outlet2State?.onOff) {
  log.info('Outlet 2 is currently on')
}
```

**When to use:**
- Reading state after plugin restart
- Verifying current state before changes
- Debugging and logging
- Conditional logic based on state

**Note:** The state is persisted across restarts automatically.

## Additional Resources

- [Matter.js Documentation](https://github.com/project-chip/matter.js)
- [Matter Specification](https://csa-iot.org/developer-resource/specifications-download-request/)
- [Homebridge Plugin Development](https://developers.homebridge.io/)
