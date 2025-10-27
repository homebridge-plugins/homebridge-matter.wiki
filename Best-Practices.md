## Best Practices

Follow these best practices to ensure robust, efficient Matter device implementations.

### 1. Always Re-register All Accessories on Startup

Unlike HAP, Matter requires you to call `registerPlatformAccessories()` for **all accessories** (including cached ones) on every plugin startup.

```typescript
export class MyPlatform implements DynamicPlatformPlugin {
  private cachedAccessories: MatterAccessory[] = []

  constructor(api: API) {
    this.api.on('didFinishLaunching', async () => {
      // Rebuild Matter accessories from cache
      const accessories = this.buildAccessories()

      // MUST register ALL accessories (cached + new) every time
      await this.api.matter.registerPlatformAccessories(
        PLUGIN_NAME,
        PLATFORM_NAME,
        accessories
      )
    })
  }

  configureAccessory(accessory: PlatformAccessory) {
    // Store cached accessories to rebuild later
    this.cachedAccessories.push(accessory)
  }

  private buildAccessories(): MatterAccessory[] {
    // Rebuild and return ALL accessories
    return this.cachedAccessories.map(cached => this.rebuildAccessory(cached))
  }
}
```

**Why this matters:**
- HAP automatically restores cached accessories via `configureAccessory()`
- Matter requires explicit re-registration each startup
- Forgetting to re-register cached accessories will cause them to disappear

### 2. Always Compare Before Updating

Avoid unnecessary updates by checking if the state actually changed:

```typescript
const currentState = accessory.clusters.onOff.onOff
if (newState !== currentState) {
  await api.matter.updateAccessoryState(
    accessory.uuid,
    api.matter.clusterNames.OnOff,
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

**Command/action handlers** (like `pause()`, `resume()`, `start()`) don't have automatic updates and MUST manually update state.

#### Examples

**❌ WRONG - Redundant Update**

```typescript
handlers: {
  onOff: {
    on: async () => {
      await myDevice.turnOn()
      await api.matter.updateAccessoryState(uuid, api.matter.clusterNames.OnOff, { onOff: true })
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
      await api.matter.updateAccessoryState(
        uuid,
        api.matter.clusterNames.RvcOperationalState,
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
      await api.matter.updateAccessoryState(
        uuid,
        api.matter.clusterNames.LevelControl,
        { currentLevel: 254 }
      )
    }
  }
}
```

### 5. Handle Errors Gracefully

Always throw errors from handlers so the Home app can be notified of failures:

```typescript
handlers: {
  onOff: {
    on: async () => {
      try {
        // Control your physical device
        await myDevice.turnOn()
        log.info('Successfully turned on device')
      } catch (error) {
        // Log the error for debugging
        log.error(`Failed to turn on device: ${error}`)

        // ✅ IMPORTANT: Re-throw the error
        // This propagates the error to the Matter protocol, which:
        // 1. Notifies the Home app that the command failed
        // 2. Prevents state from updating incorrectly
        // 3. Shows an error message to the user
        throw error
      }
    },

    off: async () => {
      try {
        await myDevice.turnOff()
        log.info('Successfully turned off device')
      } catch (error) {
        log.error(`Failed to turn off device: ${error}`)
        throw error  // Always re-throw!
      }
    },
  },
}
```

#### Why Throw Errors?

**Without throwing:**
- ❌ Home app thinks command succeeded
- ❌ State updates incorrectly (shows "on" when device is actually off)
- ❌ User has no feedback that something went wrong

**With throwing:**
- ✅ Home app displays error to user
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

### 7. Use Cluster Name Constants

Always use `api.matter.clusterNames.*` constants instead of strings:

```typescript
// ✅ CORRECT
api.matter.updateAccessoryState(
  uuid,
  api.matter.clusterNames.OnOff,
  { onOff: true }
)

// ❌ WRONG
api.matter.updateAccessoryState(uuid, 'onOff', { onOff: true })
```

**Benefits:**
- Type safety
- Autocomplete support
- Refactoring safety
- Prevents typos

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
      const { level, transitionTime } = request  // Fully typed!
      await device.setBrightness(level)
    }
  }
}
```

## Next Steps

- See the [API Reference](API-Reference) for complete method signatures
- Check [Advanced Patterns](Advanced-Patterns) for complex use cases
- Review device-specific examples in the [Device Reference](Devices-Lighting)
