## Core Concepts

Matter devices in Homebridge are **virtual devices** that bridge your physical IoT devices (cloud API, HTTP, MQTT, etc.) to the Matter protocol. Understanding this separation is crucial:

- **Physical Device**: Your actual IoT device (controlled via API, MQTT, HTTP, etc.)
- **Virtual Matter Device**: A Matter representation in Homebridge that the Home app communicates with
- **Your Plugin**: Acts as the bridge between the two, translating commands and synchronising state

## Coming from HAP? Quick Reference

**If you're familiar with HAP (HomeKit Accessory Protocol), here's the essential translation:**

|     HAP Concept     |  Matter Equivalent  | Quick Description                              |
|:-------------------:|:-------------------:|------------------------------------------------|
|    **Accessory**    |    **Endpoint**     | The device (one tile in Home app)              |
|     **Service**     |     **Cluster**     | A capability (Lightbulb, Switch, etc.)         |
| **Characteristic**  |    **Attribute**    | A property (On, Brightness, Temperature, etc.) |

**Key differences**:
- Matter uses a **declarative configuration** approach (define everything upfront) instead of HAP's object-oriented approach (add services, set characteristics)
- Both protocols automatically update the state after handlers complete successfully
- Matter's `registerPlatformAccessories()`, `unregisterPlatformAccessories()`, and `updatePlatformAccessories()` are **async** (unlike HAP's synchronous equivalents)
- Matter provides `updateAccessoryState()` and `getAccessoryState()` methods (async) for state management - these don't exist in HAP
- **Matter needs every accessory registered on every start**, including the ones restored from the cache - unlike HAP, where a restored accessory is ready after `configureAccessory()`. Handlers are functions and cannot be cached, so until a restored accessory is registered again, commands do not reach your plugin. From Homebridge v2.5.1 most commands still change the state shown in the Home app, so the app and the real device can disagree (door locks fail the command instead). It keeps its cached state

## Working with `api.matter`

Homebridge 2.0 types `api.matter` as **`MatterAPI | undefined`** — Homebridge only loads the Matter API on bridges where Matter is configured (matches `api.isMatterEnabled() === true`), so the type honestly reflects that it may not be there. Plugins must use one of three patterns to access it.

### Pattern 1 — Defensive (works whether or not Matter is enabled)

```typescript
await api.matter?.registerPlatformAccessories(PLUGIN_NAME, PLATFORM_NAME, accessories)
const uuid = api.matter?.uuid.generate('my-light')
```

Optional chaining no-ops gracefully when Matter is disabled. Use this in standalone snippets and in code paths that should keep working without Matter (e.g. a multi-protocol plugin).

### Pattern 2 — Guarded (preferred for plugins that always require Matter)

```typescript
if (!api.isMatterEnabled?.()) {
  log.warn('Matter is not enabled in Homebridge.')
  return
}
const matter = api.matter! // safe: gated by isMatterEnabled
await matter.registerPlatformAccessories(PLUGIN_NAME, PLATFORM_NAME, accessories)
```

Gate once at the top of your platform constructor, capture `api.matter!` into a local — the rest of the file uses `matter.…` with no per-call assertions.

### Pattern 3 — `BaseMatterAccessory` subclasses (used throughout this guide)

The plugin's [`BaseMatterAccessory`](https://github.com/homebridge-plugins/homebridge-matter/blob/latest/src/devices/BaseMatterAccessory.ts) base class resolves Matter once and exposes it as a non-undefined `protected readonly matter: MatterAPI`. In subclass methods, just use `this.matter.…`. In subclass constructors, capture it via the small [`getMatter`](https://github.com/homebridge-plugins/homebridge-matter/blob/latest/src/utils.ts) helper at the top, then use `matter.…` inside the `super({…})` call:

```typescript
import { getMatter } from '../utils.js'
import { BaseMatterAccessory } from './BaseMatterAccessory.js'

export class MyLightAccessory extends BaseMatterAccessory {
  constructor(api: API, log: Logger) {
    const serialNumber = 'my-light'
    const matter = getMatter(api)
    super(api, log, {
      UUID: matter.uuid.generate(serialNumber),
      displayName: 'My Light',
      deviceType: matter.deviceTypes.OnOffLight,
      // …
    })
  }

  public async sync(isOn: boolean): Promise<void> {
    // In methods: use this.matter — set by the base class
    await this.updateState(this.matter.clusterNames.OnOff, { onOff: isOn })
  }
}
```

`getMatter(api)` throws if `api.matter` is undefined, but devices are only constructed *after* the platform's `isMatterEnabled` gate, so the throw is purely defensive.

> **Examples in this wiki use Pattern 3 by default** (matching the plugin's source). Snippets that aren't inside a `BaseMatterAccessory` subclass use Pattern 1 or 2 explicitly.

## Clusters (HAP: Services)

**Clusters** are the building blocks of Matter devices, equivalent to **Services** in HAP. They define functionality and state:

- **OnOff Cluster** *(HAP: Switch/Lightbulb Service)*: Controls power state (on/off)
- **LevelControl Cluster** *(HAP: Brightness Characteristic)*: Controls brightness/level (1-254)
- **ColorControl Cluster** *(HAP: Hue/Saturation Characteristics)*: Controls color (hue/saturation/temperature)
- And many more...

Each cluster has:
- **Attributes** *(HAP: Characteristics)*: State values (e.g., `onOff: true`, `currentLevel: 127`)
- **Commands** *(HAP: Characteristic setters)*: Actions that can be invoked (e.g., `on()`, `off()`, `moveToLevel()`)

### Understanding Commands (vs HAP Characteristic Setters)

**Commands** are a new concept if you're coming from HAP. Here's how they compare:

**In HAP:**
```typescript
// You set a characteristic value, which triggers onSet
service.getCharacteristic(Characteristic.On)
  .onSet(async (value: boolean) => {
    // value is true or false
    await device.setPower(value)
  })
```

**In Matter:**
```typescript
// Separate commands are invoked for different actions
handlers: {
  onOff: {
    on: async () => {
      // Explicit "on" command was invoked
      await device.turnOn()
    },
    off: async () => {
      // Explicit "off" command was invoked
      await device.turnOff()
    },
  },
}
```

**Key differences:**

1. **Action-oriented vs Value-oriented**
   - HAP: You set a value (`true`/`false`) and interpret what to do
   - Matter: Specific commands (`on()`, `off()`) with clear intent

2. **Command Parameters**
   - Simple commands like `on()` and `off()` take no parameters
   - Complex commands like `moveToLevelWithOnOff()` receive parameters:
     ```typescript
     handlers: {
       levelControl: {
         moveToLevelWithOnOff: async (request) => {
           const level = request.level        // 1-254
           const transitionTime = request.transitionTime  // Optional
           await device.setBrightness(level)
         },
       },
     }
     ```

3. **Handler Mapping**
   - Each command maps to a handler function in your `handlers` object
   - Command names are predefined by the Matter spec (not arbitrary)
   - Common commands:
     - **OnOff**: `on()`, `off()`, `toggle()`
     - **LevelControl**: `moveToLevel()`, `moveToLevelWithOnOff()`, `step()`, `stop()`
     - **ColorControl**: `moveToHueLogic()`, `moveToSaturationLogic()`, `moveToHueAndSaturationLogic()`, `moveToColorLogic()`, `moveToColorTemperatureLogic()` - Homebridge calls the colour handlers by these `...Logic` names
     - **DoorLock**: `lockDoor()`, `unlockDoor()`

**Practical example - Brightness:**

```typescript
// HAP approach
service.getCharacteristic(Characteristic.Brightness)
  .onSet(async (value: number) => {
    // You receive the target brightness value
    await device.setBrightness(value)
  })

// Matter approach
handlers: {
  levelControl: {
    moveToLevelWithOnOff: async (request) => {
      // Command with parameters
      const targetLevel = request.level  // 1-254
      await device.setBrightness(targetLevel)
    },
  },
}
```

The command-based approach is more explicit about the user's intent and can provide additional context (like transition time for smooth dimming).

### Type-Safe Handler Arguments

Handler arguments are automatically typed via `ClusterHandlerMap`. When you define handlers in the `handlers` object, TypeScript infers the correct argument types — explicit annotations are optional.

```typescript
handlers: {
  levelControl: {
    // TypeScript automatically knows `request` is { level, transitionTime?, ... }
    moveToLevelWithOnOff: async (request) => {
      const { level, transitionTime } = request  // Fully typed with autocomplete!
      await device.setBrightness(level)
    },
  },
  colorControl: {
    // The behavior transforms the raw matter.js request before calling your handler.
    // TypeScript infers: { targetX, targetY, transitionTime }
    moveToColorLogic: async (request) => {
      const { targetX, targetY } = request  // Autocomplete works!
      await device.setColorXY(targetX / 65536, targetY / 65536)
    },
  },
}
```

**Two approaches for type annotations:**

1. **Automatic inference (recommended)** — Let `ClusterHandlerMap` provide the types. Just write `async (request) =>` and TypeScript fills in the rest:
   ```typescript
   moveToLevelWithOnOff: async (request) => { /* request is typed! */ }
   ```

2. **Explicit `MatterRequests` types** — Import and annotate when you want to be explicit about the raw matter.js types. These match the handler types for most clusters (LevelControl, DoorLock, WindowCovering, Thermostat):
   ```typescript
   import type { MatterRequests } from 'homebridge'
   moveToLevelWithOnOff: async (request: MatterRequests.MoveToLevel) => { /* ... */ }
   ```

> [!IMPORTANT]
> For **ColorControl** handlers (`moveToColorLogic`, `moveToHueAndSaturationLogic`, `moveToColorTemperatureLogic`), the behavior layer transforms the raw matter.js request before passing it to your handler. The handler argument types differ from the `MatterRequests.*` types. Use automatic inference or inline types for these handlers.

**Quick Examples:**
- `MatterRequests.MoveToLevel` — Brightness control `{ level, transitionTime?, ... }`
- `MatterRequests.LockDoor` — Door lock `{ pinCode? }`
- `MatterRequests.SetpointRaiseLower` — Thermostat `{ mode, amount }`
- `MatterRequests.GoToLiftPercentage` — Window covering `{ liftPercent100thsValue }`

**Note:** `MatterRequests` types are TypeScript-only — not available on `api.matter` at runtime.

<details>
<summary><strong>Click to see all MatterRequests types</strong></summary>

#### Level Control
```typescript
MatterRequests.MoveToLevel // { level, transitionTime?, optionsMask?, optionsOverride? }
MatterRequests.Move // { moveMode, rate?, optionsMask?, optionsOverride? }
MatterRequests.Step // { stepMode, stepSize, transitionTime?, ... }
MatterRequests.Stop // { optionsMask?, optionsOverride? }
```

#### Color Control

> **Note:** ColorControl handlers receive **behavior-transformed** arguments, not the raw `MatterRequests` types. Use automatic type inference instead.

| Handler | Receives | Note |
|---------|----------|------|
| `moveToColorLogic` | `{ targetX, targetY, transitionTime }` | NOT `colorX`/`colorY` |
| `moveToHueAndSaturationLogic` | `{ hue, saturation, transitionTime }` | Same property names |
| `moveToColorTemperatureLogic` | `{ colorTemperatureMireds, transitionTime }` | Same property names |
| `moveToHueLogic` | `{ targetHue, direction, transitionTime, isEnhancedHue }` | |
| `moveToSaturationLogic` | `{ targetSaturation, transitionTime }` | |

#### Door Lock
```typescript
MatterRequests.LockDoor // { pinCode? }
MatterRequests.UnlockDoor // { pinCode? }
```

#### Window Covering
```typescript
MatterRequests.GoToLiftPercentage // { liftPercent100thsValue }
MatterRequests.GoToTiltPercentage // { tiltPercent100thsValue }
```

#### Thermostat
```typescript
MatterRequests.SetpointRaiseLower // { mode, amount }
```

</details>

## Battery (`powerSource`)

`powerSource` is a general utility cluster, not something tied to a particular device type. Add it to **any** accessory that runs on batteries — a contact sensor, a leak sensor, a door lock, a thermostat — and Matter controllers will surface a battery reading alongside the device's normal function.

```typescript
clusters: {
  booleanState: { stateValue: true },

  powerSource: {
    status: 1,                 // 0 = Unspecified, 1 = Active, 2 = Standby, 3 = Unavailable
    order: 0,                  // 0 = primary power source
    description: 'Battery',
    batPercentRemaining: 150,  // see the half-percent note below
    batChargeLevel: 0,         // 0 = Ok, 1 = Warning, 2 = Critical
    batReplaceability: 2,      // 0 = Unspecified, 1 = Not replaceable, 2 = User replaceable, 3 = Factory replaceable
    batReplacementNeeded: false,
  },
}
```

> [!IMPORTANT]
> **Requires Homebridge v2.3.0 or later** on anything other than a robot vacuum. Before that, the cluster was only composed for `RoboticVacuumCleaner` and was silently dropped for every other device type — no warning, the battery simply never appeared on the controller.

### `batPercentRemaining` is in half-percent steps

This is the easiest thing to get wrong. Matter stores the value from `0` to `200`, where `200` means 100%. So a battery at 75% is `150`, not `75`:

```typescript
// Converting a normal 0-100 percentage for Matter
const batPercentRemaining = Math.max(0, Math.min(200, Math.round(percentage * 2)))

await this.updateState('powerSource', { batPercentRemaining, batChargeLevel })
```

Reading it back, halve it:

```typescript
const percentage = ((await this.readState('powerSource'))?.batPercentRemaining ?? 0) / 2
```

### Rechargeable batteries

The feature set is chosen from the attributes you declare:

| You declare | Composed as |
| --- | --- |
| any battery attribute (`bat...`) | `Battery` and `Rechargeable` |
| no battery attributes | `Wired` |

Every battery gets `Rechargeable` (Homebridge v2.3.0 or later), so a device that starts reporting its charge state later is not rejected. If you leave out `batChargeState`, Homebridge sets it to `0` (Unknown). A rechargeable device (a robot vacuum, say) should declare a real charge state and keep it updated.

### Read-only devices work too

Sensors are read-only — they have no commands, so they declare no `handlers` at all. A battery still composes on them; nothing else is required. The `ContactSensorAccessory` in this plugin is a worked example of exactly that.

### Update at a sensible cadence

Battery levels move slowly. Update when your device actually reports a new reading, not on a short timer — every update is pushed to subscribed controllers.

## Endpoints vs Clusters (HAP: Accessories vs Services)

Understanding the relationship between endpoints and clusters is fundamental to Matter architecture.

### The Hierarchy

```
Matter Node (Homebridge instance)
  └── Endpoint 1 (e.g., "Living Room Light")
      ├── Cluster: OnOff
      ├── Cluster: LevelControl
      └── Cluster: ColorControl
  └── Endpoint 2 (e.g., "Bedroom Light")
      ├── Cluster: OnOff
      └── Cluster: LevelControl
  └── Endpoint 3 (e.g., "Temperature Sensor")
      └── Cluster: TemperatureMeasurement
```

### Endpoints

**Endpoints** are individual addressable "devices" or "sub-devices" within a Matter node.

- Each endpoint represents **one accessory** that appears in Home app
- Each endpoint has a **device type** (OnOffLight, DimmableLight, TemperatureSensor, etc.)
- Endpoints are numbered (Endpoint 0 is reserved for root/node-level, Endpoint 1+ are your devices)
- Each endpoint appears as a **separate tile** in Home app

**Examples**:
- A single smart bulb = 1 endpoint
- A 3-gang light switch = 3 endpoints (one per switch)
- A combo device (light + motion sensor) = 2 endpoints

### Clusters

**Clusters** are the functional building blocks **within** an endpoint.

- Each cluster provides a **specific capability** (power control, brightness, temperature sensing, etc.)
- Clusters contain **attributes** (state values) and **commands** (actions)
- Multiple clusters combine to create the full functionality of an endpoint
- Clusters are reusable across different device types

**Examples**:
- **OnOff cluster**: Provides on/off capability
- **LevelControl cluster**: Provides brightness/level control
- **TemperatureMeasurement cluster**: Provides temperature reading

### In Practice

When you create a Matter accessory in Homebridge:

```typescript
const matter = api.matter! // see "Working with api.matter" above
const accessory = {
  // This creates an ENDPOINT
  UUID: matter.uuid.generate('my-light'),
  displayName: 'Living Room Light',
  deviceType: matter.deviceTypes.DimmableLight,

  // These are CLUSTERS within the endpoint
  clusters: {
    onOff: { onOff: false }, // OnOff cluster
    levelControl: { currentLevel: 127 }, // LevelControl cluster
  },
}
```

**Key Points**:
- **Each accessory you create = 1 endpoint**
- The `clusters` object defines which clusters (capabilities) the endpoint has
- The device type determines which clusters are required/optional for that endpoint

### HAP vs Matter: Detailed Comparison

For HAP developers, here's how common patterns translate:

| Aspect                    | HAP                                                   | Matter                                                   |
|---------------------------|-------------------------------------------------------|----------------------------------------------------------|
| **Structure**             | Object-oriented (classes, methods)                    | Configuration-based (objects)                            |
| **Services/Clusters**     | Added dynamically with `addService()`                 | Defined upfront in `clusters` object                     |
| **Handlers**              | Registered per-characteristic (`onSet`, `onGet`)      | Grouped by cluster in `handlers` object                  |
| **State Updates**         | `updateCharacteristic()` per characteristic           | `updateAccessoryState()` per cluster                     |
| **Reading State**         | Via getter methods or cached values                   | `await api.matter.getAccessoryState(uuid, 'onOff')` |
| **Multiple Capabilities** | Multiple services on one accessory                    | Multiple clusters in one endpoint                        |
| **Automatic Updates**     | Automatic after handlers, manual for external changes | Automatic after handlers, manual for external changes    |

## The Two-Way Flow Architecture

There are **TWO separate flows** for every Matter device, which is similar to HAP.

### Flow A: Home App → Physical Device (AUTOMATIC)

When a user controls the device via the Home app:

```
1. User taps in Home App
2. Matter command received by Homebridge
3. Your handler runs (e.g., on(), off(), moveToLevel())
4. You control your physical device (API call, MQTT, etc.)
5. Homebridge AUTOMATICALLY updates Matter state
6. All controllers (iPhone, iPad, etc.) are notified
```

**✅ Key Point**: After your handler completes, Homebridge **automatically** updates the Matter state for most handlers. See [State Management](State-Management#updating-state) for details on when manual updates are needed.

### Flow B: Physical Device → Home App (MANUAL)

When your physical device changes externally (button press, cloud app, automation):

```
1. Physical device changes state
2. ❌ Homebridge has NO IDEA this happened!
3. You MUST detect the change (events/polling)
4. You MUST call api.matter?.updateAccessoryState() (or this.updateState() in a BaseMatterAccessory subclass)
5. Then all controllers are notified
```

**⚠️ Key Point**: You **must** monitor your device and explicitly update Matter state when the physical device changes.

```typescript
// Example: MQTT listener detecting external changes (inside a BaseMatterAccessory subclass)
mqttClient.on('message', async (topic, message) => {
  const deviceState = JSON.parse(message.toString())
  const deviceIsOn = deviceState.state === 'ON'

  // Check if state changed
  const currentMatterState = (await api.matter!.getAccessoryState(accessory.UUID, 'onOff'))?.onOff
  if (deviceIsOn !== currentMatterState) {
    // ✅ Update Matter state - this is required!
    await this.updateState(this.matter.clusterNames.OnOff, { onOff: deviceIsOn })
  }
})
```

> Outside a `BaseMatterAccessory` subclass, the equivalent call is `await api.matter?.updateAccessoryState(uuid, api.matter?.clusterNames.OnOff, { onOff: deviceIsOn })`.

### Why No Automatic Detection?

Your physical device is **not** a Matter device—it's a regular IoT device (HTTP, MQTT, cloud API, etc.). The virtual Matter device in Homebridge cannot magically detect when your physical device changes. You must explicitly tell Homebridge when changes occur.
