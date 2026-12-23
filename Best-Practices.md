## Best Practices

Follow these best practices to ensure robust, efficient Matter device implementations.

### 1. Register Every Accessory on Every Start

Unlike HAP, a Matter accessory restored from the cache is **not** ready to use on its own. Call `registerPlatformAccessories()` for every accessory on every start, including the ones Homebridge handed to `configureMatterAccessory()`.

```typescript
export class MyPlatform implements DynamicPlatformPlugin {
  private readonly cachedAccessories = new Map<string, MatterAccessory>()

  constructor(private readonly log: Logging, _config: PlatformConfig, private readonly api: API) {
    this.api.on('didFinishLaunching', async () => {
      // Always catch errors here: a failed promise that nobody catches stops Homebridge
      try {
        // Build every accessory the plugin should expose - new ones and cached ones alike
        const accessories = this.discoverAccessories()

        // Register them all, every start
        await this.api.matter?.registerPlatformAccessories(
          PLUGIN_NAME,
          PLATFORM_NAME,
          accessories
        )

        // Once registered, bring each restored accessory up to date
        for (const accessory of accessories) {
          if (this.cachedAccessories.has(accessory.UUID)) {
            await this.api.matter?.updateAccessoryState(accessory.UUID, 'onOff', { onOff: this.readDevicePower(accessory) })
          }
        }
      } catch (error) {
        this.log.error('Could not register the Matter accessories:', error)
      }
    })
  }

  configureMatterAccessory(accessory: MatterAccessory) {
    // Called for each cached accessory - keep a reference, nothing more
    this.cachedAccessories.set(accessory.UUID, accessory)
  }
}
```

**Why this matters:**
- Handlers are functions and cannot be cached, so until a restored accessory is registered again, commands do not reach your plugin. From Homebridge v2.5.1 most commands still change the state shown in the Home app, so the app and the real device can disagree (door locks fail the command instead).
- A restored accessory keeps its cached state. The `clusters` values you pass are only the starting state for a **new** accessory, so they will not overwrite what the cache holds. Exception, from Homebridge v2.5.1: a value you declare differently from the last time you registered the accessory is treated as a new setting, and is used.
- To set the current state of a restored accessory, call `updateAccessoryState()` once the `registerPlatformAccessories()` promise has resolved.

### 2. Always Compare Before Updating

Avoid unnecessary updates by checking if the state actually changed:

```typescript
const currentState = (await api.matter!.getAccessoryState(accessory.UUID, 'onOff'))?.onOff
if (newState !== currentState) {
  await api.matter?.updateAccessoryState(
    accessory.UUID,
    api.matter?.clusterNames.OnOff,
    { onOff: newState }
  )
}
```

**Why this matters:**
- Reduces unnecessary network traffic
- Prevents update loops
- Improves performance
- Avoids flooding the Matter network with redundant updates

### 3. Use Events Over Polling

Whenever possible, use event-based updates (MQTT, WebSocket, webhooks) instead of polling for better performance and user experience.

```typescript
// ✅ GOOD: Event-based (instant, efficient)
mqttClient.on('message', (topic, message) => {
  // Update Matter state when event received
  updateMatterState(message)
})

// ⚠️ OK: Polling as fallback (delayed, overhead)
setInterval(async () => {
  const state = await pollDevice()
  updateMatterState(state)
}, 5000)
```

**Benefits of events:**
- Instant updates (no delay)
- Lower network overhead
- Better battery life (for battery-powered devices)
- Reduced API rate limit concerns

### 4. Don't Update the Same Attribute in Handlers

**Attribute-controlling handlers** (like `on()`, `off()`, `moveToLevel()`) automatically update their own attribute. Only manually update OTHER attributes (side effects) or for external changes (Flow B).

**Command/action handlers** (like `pause()`, `resume()`) don't have automatic updates and MUST manually update state.

#### Examples

**❌ WRONG - Redundant Update**

```typescript
handlers: {
  onOff: {
    on: async () => {
      await myDevice.turnOn()
      await api.matter?.updateAccessoryState(uuid, api.matter?.clusterNames.OnOff, { onOff: true })
      // Redundant! onOff is already updated automatically
    }
  }
}
```

**✅ CORRECT - No Manual Update Needed**

```typescript
handlers: {
  onOff: {
    on: async () => {
      await myDevice.turnOn()
      // State automatically updated
    }
  }
}
```

**✅ CORRECT - Manual Update Required for Command Handlers**

```typescript
handlers: {
  rvcOperationalState: {
    pause: async () => {
      await myVacuum.pause()
      // MUST manually update - no automatic inference possible
      await api.matter?.updateAccessoryState(
        uuid,
        api.matter?.clusterNames.RvcOperationalState,
        { operationalState: 2 }
      )
    }
  }
}
```

**✅ CORRECT - Update Different Attribute as Side Effect**

```typescript
handlers: {
  onOff: {
    on: async () => {
      await myDevice.turnOn()
      // Light resets to 100% when turned on, so update brightness too
      await api.matter?.updateAccessoryState(
        uuid,
        api.matter?.clusterNames.LevelControl,
        { currentLevel: 254 }
      )
    }
  }
}
```

### 5. Handle Errors Gracefully

Always throw errors from handlers so the Home app can be notified of failures. Delegate non-trivial handler bodies to private methods on the class — keeps the cluster declaration readable and makes the side effects easy to find:

```typescript
// In your BaseMatterAccessory subclass:
handlers: {
  onOff: {
    on: async () => this.handleOn(),
    off: async () => this.handleOff(),
  },
}

private async handleOn(): Promise<void> {
  try {
    await myDevice.turnOn()
    this.logInfo('successfully turned on device')
  } catch (error) {
    this.logError('failed to turn on device:', error)

    // ✅ IMPORTANT: Re-throw — see Error Handling guide for MatterStatus types.
    // 1. Notifies the Home app that the command failed
    // 2. Prevents state from updating incorrectly
    // 3. Home shows a brief spinner or ⚠️ and the tile goes back to its last state
    throw error
  }
}

private async handleOff(): Promise<void> {
  try {
    await myDevice.turnOff()
    this.logInfo('successfully turned off device')
  } catch (error) {
    this.logError('failed to turn off device:', error)
    throw error // Always re-throw!
  }
}
```

#### Why Throw Errors?

**Without throwing:**
- ❌ Home app thinks command succeeded
- ❌ State updates incorrectly (shows "on" when device is actually off)
- ❌ User has no feedback that something went wrong

**With throwing:**
- ✅ Home app shows the command failed (a spinner or ⚠️, then the tile goes back)
- ✅ State remains unchanged (accurate)
- ✅ User knows to try again or investigate the issue

### 6. Log Clearly

Distinguish between the two flows in your logs:

```typescript
// Flow A: Home app → Physical device
log.info('[Matter] Home app → Device: Turning light ON')

// Flow B: Physical device → Home app
log.info('[Matter] Device → Home app: Light state changed to ON')
```

**Helpful logging patterns:**

```typescript
// Include device identifier
log.info(`[Light-${deviceId}] Command received: ON`)

// Log both request and result
log.info('[Thermostat] Setting temperature to 22°C')
log.info('[Thermostat] Temperature set successfully')

// Log errors with context
log.error(`[Lock] Failed to unlock: ${error.message}`)
```

> **Tip:** Inside a `BaseMatterAccessory` subclass, use `this.logInfo` / `this.logDebug` / `this.logWarn` / `this.logError` — they prefix every line with `[displayName]` automatically. See [State Management → Typed Helpers](State-Management#typed-helpers-in-basematteraccessory).

### 7. Prefer Cluster Name Constants

`api.matter?.clusterNames.*` constants and plain strings are both typed - a cluster name string is checked against the known names, and both give autocomplete:

```typescript
// ✅ Preferred
api.matter?.updateAccessoryState(
  uuid,
  api.matter?.clusterNames.OnOff,
  { onOff: true }
)

// ✅ Also fine - typed
api.matter?.updateAccessoryState(uuid, 'onOff', { onOff: true })
```

**Why constants are nice:**
- One place to find every cluster name
- Refactoring safety

### 8. Validate State Values

Ensure values are within valid ranges before updating:

```typescript
// Brightness: 1-254
const level = Math.max(1, Math.min(254, brightness))

// Hue: 0-254
const hue = Math.max(0, Math.min(254, hueValue))

// Percentage: 0-100
const percentage = Math.max(0, Math.min(100, value))
```

### 9. Handle Device Unavailability

Gracefully handle cases where physical devices are offline:

```typescript
handlers: {
  onOff: {
    on: async () => {
      if (!device.isConnected()) {
        log.error('Device is offline')
        throw new Error('Device unreachable')
      }

      await device.turnOn()
    }
  }
}
```

### 10. Clean Up Resources

Properly clean up connections and timers when your plugin stops:

```typescript
export class MyPlatform {
  private intervals: NodeJS.Timeout[] = []
  private mqttClient?: mqtt.Client

  constructor() {
    // Setup cleanup on shutdown
    this.api.on('shutdown', () => {
      this.cleanup()
    })
  }

  cleanup() {
    // Clear all intervals
    this.intervals.forEach(interval => clearInterval(interval))

    // Close MQTT connection
    this.mqttClient?.end()

    log.info('Cleanup complete')
  }
}
```

### 11. Use TypeScript for Type Safety

Leverage TypeScript's type system for safer code:

```typescript
import type { API, MatterRequests } from 'homebridge'

// Type-safe handler parameters
handlers: {
  levelControl: {
    moveToLevelWithOnOff: async (request: MatterRequests.MoveToLevel) => {
      const { level, transitionTime } = request // Fully typed!
      await device.setBrightness(level)
    }
  }
}
```

### 12. Advertise Matter Support in `package.json`

Add the `supports-matter` keyword to your plugin's `package.json`, next to the `homebridge-plugin` keyword you already have:

```json
{
  "keywords": [
    "homebridge-plugin",
    "supports-matter"
  ]
}
```

From Homebridge UI v5.28.0, plugins with this keyword show a Matter badge on their plugin card, so users can see which plugins expose accessories to Matter before installing.

Only add it if your plugin registers Matter accessories itself. It is not for plugins that only produce HAP accessories. Homebridge does not turn those into Matter accessories.

See [Matter Plugins](https://github.com/homebridge/homebridge/wiki/Matter-Plugins) for more detail.
