## Error Handling

Comprehensive guide to error handling in Matter devices for Homebridge plugins.

---

## Table of Contents

- [Overview](#overview)
- [Why Use Error Handling](#why-use-error-handling)
- [Available Error Types](#available-error-types)
- [When to Use Each Error](#when-to-use-each-error)
- [Getting the Error Classes](#getting-the-error-classes)
- [How to Use Errors](#how-to-use-errors)
- [Where to Use Errors](#where-to-use-errors)
- [Examples](#examples)
- [Best Practices](#best-practices)

---

## Overview

Matter protocol errors allow your plugin to communicate specific failure conditions to Matter controllers (like Apple Home) without crashing your accessory. When you throw a `MatterStatus` error, Homebridge sends a proper Matter protocol status code to the controller, keeping your device online while informing the user that an operation failed.

**What happens without error handling:**
- ❌ Accessory disappears from Home app
- ❌ No user feedback about what went wrong
- ❌ Requires re-pairing the device

**What happens with error handling:**
- ✅ Accessory stays visible and functional
- ✅ Home app shows a spinner or brief exclamation icon
- ✅ Accessory reverts to its previous state
- ✅ User can retry the operation
- ✅ Other commands continue to work

> [!NOTE]
> The Home app does not display specific error messages or types to users. When a command fails, users see:
> 1. A brief spinner or exclamation icon (⚠️)
> 2. The accessory tile reverts to its previous state
> 3. No detailed error message is shown
>
> **Error types are primarily for logging and debugging**, not end-user messages. They help you diagnose issues in logs but don't provide different UI feedback in the Home app.

---

## Automatic Error Protection

> [!IMPORTANT]
> **All handlers are automatically protected from errors!**
>
> Homebridge wraps all your handlers in error handling code. This means:
> - **If you throw a `MatterStatus` error:** It's sent to the controller with the specific status code
> - **If you throw ANY other error:** It's automatically caught and converted to `Status.Failure` (generic error)
> - **Your accessory stays online** regardless of what error occurs

**Example - What Happens Behind the Scenes:**

```typescript
// Your handler code:
handlers: {
  onOff: {
    on: async () => {
      await myDeviceAPI.turnOn() // This might throw various errors
    }
  }
}

// What Homebridge does internally:
try {
  await yourHandler() // Your code runs here
} catch (error) {
  // If you threw a MatterStatus error, use it as-is
  if (await isMatterStatusError(error)) {
    throw error // Status.Timeout, Status.Busy, etc.
  }

  // Otherwise, wrap any other error as Status.Failure
  const message = error instanceof Error ? error.message : String(error)
  throw new StatusResponseError(`Failed to turn on: ${message}`, Status.Failure)
}
```

**What This Means:**

1. **You don't HAVE to use `MatterStatus` errors** - Your accessory will still work and stay online
2. **Using `MatterStatus` errors is optional but recommended** - Gives more specific error information to users
3. **Any uncaught error becomes `Status.Failure`** - Generic error (status code 1)
4. **Your error messages are preserved** - The original error message is included in the failure message
5. **All device types are protected** - This works for ALL handler types across ALL device types

**Comprehensive Coverage:**

This error protection works for all handler types across all device categories:
- ✅ **Lighting**: OnOff, LevelControl, ColorControl
- ✅ **Switches & Outlets**: OnOff
- ✅ **Sensors**: All sensor types (read-only, no commands)
- ✅ **HVAC**: Thermostat, Fan
- ✅ **Closure**: WindowCovering, DoorLock
- ✅ **Robotic**: RvcRunMode, RvcCleanMode, RvcOperationalState, ServiceArea
- ✅ **General**: Identify
- ✅ **Custom Devices**: Any custom handlers you create

Every command handler you write is automatically wrapped with error protection!

**Comparison:**

```typescript
// Option 1: No error handling in your code
handlers: {
  onOff: {
    on: async () => {
      await myDeviceAPI.turnOn() // If this throws, becomes Status.Failure
    }
  }
}
// Home app: Shows spinner/exclamation, reverts to previous state ✅
// Logs: "Failed to turn on: [generic error message]"
// Status: Accessory stays online ✅

// Option 2: Using MatterStatus errors (recommended)
handlers: {
  onOff: {
    on: async () => {
      try {
        await myDeviceAPI.turnOn()
      } catch (error) {
        if (error.code === 'TIMEOUT') {
          throw await matterStatusError('Timeout', 'Device did not respond')
        }
        throw await matterStatusError('Failure', 'Unknown error')
      }
    }
  }
}
// Home app: Shows spinner/exclamation, reverts to previous state ✅
// Logs: "Device did not respond (Status.Timeout)" - More specific!
// Status: Accessory stays online ✅
```

**Key Difference:** Both options result in the same Home app behavior, but Option 2 provides better error information in your Homebridge logs for debugging.

---

## Why Use Error Handling

### 1. **Device Reliability**

When your device API fails (network timeout, device offline, etc.), throwing proper errors prevents the entire accessory from crashing.

**Without error handling:**
```typescript
handlers: {
  onOff: {
    on: async () => {
      await myDeviceAPI.turnOn() // If this fails, accessory crashes!
    }
  }
}
```

**With error handling:**
```typescript
handlers: {
  onOff: {
    on: async () => {
      try {
        await myDeviceAPI.turnOn()
      } catch (error) {
        throw await matterStatusError('Timeout', 'Device did not respond')
      }
    }
  }
}
```

### 2. **Logging and Debugging**

**This is the primary benefit of using specific error types.** Clear error types make it easier to diagnose issues in your Homebridge logs:

- `matterStatusError('Busy', ...)` → Concurrency issue (multiple commands at once)
- `matterStatusError('Timeout', ...)` → Network/connection problem
- `matterStatusError('ConstraintError', ...)` → Invalid value (out of range)
- `matterStatusError('InvalidInState', ...)` → State conflict (e.g., trying to unlock when alarm is armed)

**Example log output:**
```
[Matter/OnOff] Error handling on command: StatusResponseError: Device did not respond within 5 seconds (Status.Timeout)
```

This gives you immediate insight into what went wrong, without needing to dig through generic error messages.

### 3. **User Experience**

While the Home app doesn't show your specific error message, proper error handling ensures:
- ✅ Accessory stays visible (no disappearing)
- ✅ Accessory remains functional for retry
- ✅ State reverts gracefully to previous value
- ✅ User can immediately try again

**What the user sees in the Home app:**
- Brief spinner or exclamation icon (⚠️)
- Tile reverts to previous state
- Can tap again to retry

### 4. **Matter Protocol Compliance**

The Matter protocol specifies status codes for different error conditions. Using `MatterStatus` ensures your plugin sends protocol-compliant responses that Matter controllers can handle correctly.

### 5. **Error Context Preservation**

Your error messages are included in logs even when auto-converted to `Status.Failure`. This helps you (and your users who submit logs) understand what went wrong:

```typescript
// Your code throws:
throw new Error('API returned 503 - Service Unavailable')

// Homebridge logs:
[Matter/OnOff] Failed to turn on: API returned 503 - Service Unavailable
```

---

## Available Error Types

Raise these with the `matterStatusError` helper described in
[Getting the Error Classes](#getting-the-error-classes):

### `matterStatusError('Busy', ...)`

**Status Code:** 156 (Busy)
**When to use:** Device cannot handle the request because it's processing another operation

**Example:**
```typescript
throw await matterStatusError('Busy', 'Device is processing another command')
```

---

### `matterStatusError('Timeout', ...)`

**Status Code:** 148 (Timeout)
**When to use:** Operation timed out waiting for device response

**Example:**
```typescript
throw await matterStatusError('Timeout', 'Device did not respond within 5 seconds')
```

---

### `matterStatusError('ConstraintError', ...)`

**Status Code:** 135 (ConstraintError)
**When to use:** Value is out of range or doesn't meet constraints

**Example:**
```typescript
throw await matterStatusError('ConstraintError', 'Brightness must be between 0-100')
```

---

### `matterStatusError('InvalidAction', ...)`

**Status Code:** 128 (InvalidAction)
**When to use:** Command is malformed or has invalid field values

**Example:**
```typescript
throw await matterStatusError('InvalidAction', 'Invalid color value provided')
```

---

### `matterStatusError('InvalidInState', ...)`

**Status Code:** 203 (InvalidInState)
**When to use:** Current operational state prevents the requested operation

**Example:**
```typescript
throw await matterStatusError('InvalidInState', 'Cannot unlock door while alarm is armed')
```

---

### `matterStatusError('Failure', ...)`

**Status Code:** 1 (Failure)
**When to use:** Generic failure when no specific error applies

**Example:**
```typescript
throw await matterStatusError('Failure', 'Device returned an error')
```

---

### `matterStatusError('ResourceExhausted', ...)`

**Status Code:** 137 (ResourceExhausted)
**When to use:** Device has insufficient resources to handle the request

**Example:**
```typescript
throw await matterStatusError('ResourceExhausted', 'Maximum number of scenes reached')
```

---

### `matterStatusError('PermissionDenied', ...)`

**Status Code:** 15 (UnsupportedAccess)
**When to use:** Access control prevents the operation

**Example:**
```typescript
throw await matterStatusError('PermissionDenied', 'User does not have permission to unlock')
```

---

### `matterStatusError('NotFound', ...)`

**Status Code:** 139 (NotFound)
**When to use:** Requested resource or entity doesn't exist

**Example:**
```typescript
throw await matterStatusError('NotFound', 'Scene not found')
```

---

## When to Use Each Error

|      Error Type       |        Use Case        | Example Scenario                                             |
|:---------------------:|:----------------------:|--------------------------------------------------------------|
|        `Busy`         | Concurrent operations  | Turning on light while it's already processing a dim command |
|       `Timeout`       |  Network/API timeouts  | Cloud API didn't respond within timeout period               |
|   `ConstraintError`   |     Invalid values     | Setting brightness to 300 (max is 254)                       |
|    `InvalidAction`    |   Malformed requests   | Invalid color format or missing required parameter           |
|   `InvalidInState`    |    State conflicts     | Opening locked door, turning on device in maintenance mode   |
|       `Failure`       |     Generic errors     | Unknown device error, API error without specific code        |
|  `ResourceExhausted`  |     Limit reached      | Too many simultaneous connections, memory full               |
|  `PermissionDenied`   |    Security/access     | User lacks credentials, parental controls active             |
|      `NotFound`       |    Missing resource    | Requested scene/preset doesn't exist                         |

---

## Getting the Error Classes

> [!IMPORTANT]
> **Do not import `MatterStatus` at the top of a module.**
>
> Homebridge's own documentation shows `import { MatterStatus } from 'homebridge'`, and on a
> standard Homebridge UI install that works. It is still worth avoiding, for one reason:
> `MatterStatus` is a **value**, not a type, so that import makes Node resolve the `homebridge`
> package the moment your file is loaded.
>
> On setups that keep Homebridge in a different directory tree from the plugins — Jeedom and
> other custom installs — Node cannot resolve it, the import throws, and because the platform
> imports every accessory file at startup, **the entire plugin fails to load**. Not just the one
> accessory that wanted the error class. This is what happened in
> [homebridge-matter#5](https://github.com/homebridge-plugins/homebridge-matter/issues/5).

Instead, look the classes up only at the moment you actually need one:

```typescript
// utils.ts
type MatterStatusKind
  = | 'Busy'
    | 'ConstraintError'
    | 'Failure'
    | 'InvalidAction'
    | 'InvalidInState'
    | 'NotFound'
    | 'PermissionDenied'
    | 'ResourceExhausted'
    | 'Timeout'

let matterStatus: any

/** Build a Matter protocol status error, without importing at load time. */
export async function matterStatusError(kind: MatterStatusKind, message: string): Promise<Error> {
  try {
    matterStatus ??= (await import('homebridge')).MatterStatus
    return new matterStatus[kind](message)
  } catch {
    // homebridge could not be resolved - still fail the command, just generically
    return new Error(message)
  }
}

/** Check whether an error is a Matter protocol error. */
export async function isMatterStatusError(error: unknown): Promise<boolean> {
  try {
    matterStatus ??= (await import('homebridge')).MatterStatus
    return matterStatus.isMatterProtocolError(error)
  } catch {
    return false
  }
}
```

The dynamic `import()` is cached by Node after the first call, so this costs nothing on
repeat use, and the package is never touched unless an error is actually raised.

Every example in this guide uses these helpers. If you prefer the direct import, it will work
on ordinary installs — you are simply accepting that your plugin will not load on the unusual
ones.

> [!NOTE]
> The cleanest fix would be for Homebridge to expose these classes on `api.matter`, the way it
> already exposes `uuid`, `deviceTypes` and `clusters` — then no plugin would need to import the
> `homebridge` package at runtime at all. That has been raised upstream. If it lands, these
> helpers can be replaced with a straight `api.matter` lookup.

---

## How to Use Errors

### Basic Usage

```typescript
const matter = api.matter! // see "Working with api.matter"
const accessory: MatterAccessory = {
  UUID: matter.uuid.generate('my-light'),
  displayName: 'My Light',
  deviceType: matter.deviceTypes.OnOffLight,
  serialNumber: 'LIGHT-001',
  manufacturer: 'My Company',
  model: 'Smart Light',

  clusters: {
    onOff: { onOff: false }
  },

  handlers: {
    onOff: {
      on: async () => {
        try {
          await myDeviceAPI.turnOn()
        } catch (error) {
          if (error.code === 'TIMEOUT') {
            throw await matterStatusError('Timeout', 'Device did not respond')
          } else if (error.code === 'BUSY') {
            throw await matterStatusError('Busy', 'Device is processing another command')
          } else {
            throw await matterStatusError('Failure', 'Failed to turn on light')
          }
        }
      }
    }
  }
}
```

### Type Checking

Use the helper function to check if an error is a Matter protocol error:

```typescript
handlers: {
  levelControl: {
    moveToLevel: async (request) => {
      try {
        await myDeviceAPI.setBrightness(request.level)
      } catch (error) {
        // If plugin logic already threw a MatterStatus error, re-throw it
        if (await isMatterStatusError(error)) {
          throw error
        }

        // Otherwise wrap in generic error
        throw await matterStatusError('Failure', 'Failed to set brightness')
      }
    }
  }
}
```

---

## Where to Use Errors

### 1. **Command Handlers**

Throw errors in command handlers when operations fail:

```typescript
handlers: {
  onOff: {
    on: async () => {
      const response = await fetch('http://device/api/on', {
        signal: AbortSignal.timeout(5000)
      })

      if (!response.ok) {
        throw await matterStatusError('Failure', 'Device API returned error')
      }
    },
    off: async () => {
      // Handle off command
    }
  }
}
```

### 2. **Value Validation**

Validate values before sending to device:

```typescript
handlers: {
  levelControl: {
    moveToLevel: async (request: MatterRequests.MoveToLevel) => {
      const { level } = request

      // Validate level is in valid range
      if (level < 1 || level > 254) {
        throw await matterStatusError('ConstraintError', 
          `Level ${level} is out of range (1-254)`
        )
      }

      await myDeviceAPI.setBrightness(level)
    }
  }
}
```

### 3. **State Checks**

Check device state before allowing operations:

```typescript
handlers: {
  doorLock: {
    unlockDoor: async () => {
      if (this.alarmArmed) {
        throw await matterStatusError('InvalidInState', 
          'Cannot unlock door while alarm is armed'
        )
      }

      await myDeviceAPI.unlock()
    }
  }
}
```

### 4. **Async Operations**

Handle timeouts and network errors:

```typescript
handlers: {
  onOff: {
    on: async () => {
      try {
        const controller = new AbortController()
        const timeoutId = setTimeout(() => controller.abort(), 5000)

        await fetch('http://device/api/on', {
          signal: controller.signal
        })

        clearTimeout(timeoutId)
      } catch (error) {
        if (error.name === 'AbortError') {
          throw await matterStatusError('Timeout', 'Device did not respond within 5 seconds')
        }
        throw await matterStatusError('Failure', 'Network error')
      }
    }
  }
}
```

---

## Examples

### Example 1: Light with Timeout Handling

```typescript
import type { API, Logger } from 'homebridge'

import { getMatter } from '../utils.js'
import { BaseMatterAccessory } from './BaseMatterAccessory.js'

export class MyLightAccessory extends BaseMatterAccessory {
  constructor(api: API, log: Logger) {
    const matter = getMatter(api)
    super(api, log, {
      UUID: matter.uuid.generate('my-smart-light'),
      displayName: 'Smart Light',
      deviceType: matter.deviceTypes.DimmableLight,
      serialNumber: 'LIGHT-001',
      manufacturer: 'My Company',
      model: 'Smart Light Pro',

      clusters: {
        onOff: { onOff: false },
        levelControl: {
          currentLevel: 127,
          minLevel: 1,
          maxLevel: 254
        }
      },

      handlers: {
        onOff: {
          on: async () => this.handleOn(),
          off: async () => this.handleOff()
        },
        levelControl: {
          moveToLevel: async request => this.handleSetLevel(request)
        }
      }
    })
  }

  private async handleOn(): Promise<void> {
    try {
      const response = await this.apiCall('/light/on', { timeout: 5000 })

      if (!response.success) {
        if (response.code === 'BUSY') {
          throw await matterStatusError('Busy', 'Light is processing another command')
        }
        throw await matterStatusError('Failure', 'Failed to turn on light')
      }
    } catch (error) {
      // Re-throw Matter errors as-is
      if (await isMatterStatusError(error)) {
        throw error
      }

      // Handle timeout
      if (error.code === 'ETIMEDOUT') {
        throw await matterStatusError('Timeout', 'Light did not respond within 5 seconds')
      }

      // Generic error
      throw await matterStatusError('Failure', 'Network error while turning on light')
    }
  }

  private async handleOff(): Promise<void> {
    try {
      await this.apiCall('/light/off', { timeout: 5000 })
    } catch (error) {
      if (await isMatterStatusError(error)) {
        throw error
      }
      if (error.code === 'ETIMEDOUT') {
        throw await matterStatusError('Timeout', 'Light did not respond')
      }
      throw await matterStatusError('Failure', 'Failed to turn off light')
    }
  }

  private async handleSetLevel(request: MatterRequests.MoveToLevel): Promise<void> {
    const { level } = request

    // Validate level
    if (level < 1 || level > 254) {
      throw await matterStatusError('ConstraintError', 
        `Brightness level ${level} is out of range (1-254)`
      )
    }

    try {
      const brightness = Math.round((level / 254) * 100)
      await this.apiCall('/light/brightness', {
        brightness,
        timeout: 5000
      })
    } catch (error) {
      if (await isMatterStatusError(error)) {
        throw error
      }
      throw await matterStatusError('Failure', 'Failed to set brightness')
    }
  }

  private async apiCall(path: string, options: any): Promise<any> {
    // Your API implementation
  }
}
```

### Example 2: Door Lock with State Validation

```typescript
import type { API, Logger } from 'homebridge'

import { getMatter } from '../utils.js'
import { BaseMatterAccessory } from './BaseMatterAccessory.js'

export class SmartLockAccessory extends BaseMatterAccessory {
  private alarmArmed = false
  private maintenanceMode = false

  constructor(api: API, log: Logger) {
    const matter = getMatter(api)
    super(api, log, {
      UUID: matter.uuid.generate('my-smart-lock'),
      displayName: 'Front Door Lock',
      deviceType: matter.deviceTypes.DoorLock,
      serialNumber: 'LOCK-001',
      manufacturer: 'My Company',
      model: 'Smart Lock Pro',

      clusters: {
        doorLock: {
          lockState: matter.types.DoorLock.LockState.Locked
        }
      },

      handlers: {
        doorLock: {
          lockDoor: async () => this.handleLock(),
          unlockDoor: async () => this.handleUnlock()
        }
      }
    })
  }

  private async handleLock(): Promise<void> {
    if (this.maintenanceMode) {
      throw await matterStatusError('InvalidInState', 
        'Lock is in maintenance mode'
      )
    }

    try {
      await this.deviceAPI.lock()
    } catch (error) {
      if (error.code === 'JAMMED') {
        throw await matterStatusError('Failure', 'Lock mechanism is jammed')
      }
      throw await matterStatusError('Failure', 'Failed to lock door')
    }
  }

  private async handleUnlock(): Promise<void> {
    // Check if alarm is armed
    if (this.alarmArmed) {
      throw await matterStatusError('InvalidInState', 
        'Cannot unlock door while security alarm is armed'
      )
    }

    // Check maintenance mode
    if (this.maintenanceMode) {
      throw await matterStatusError('InvalidInState', 
        'Lock is in maintenance mode'
      )
    }

    try {
      await this.deviceAPI.unlock()
    } catch (error) {
      if (error.code === 'LOW_BATTERY') {
        throw await matterStatusError('Failure', 'Battery too low to unlock')
      }
      if (error.code === 'JAMMED') {
        throw await matterStatusError('Failure', 'Lock mechanism is jammed')
      }
      throw await matterStatusError('Failure', 'Failed to unlock door')
    }
  }
}
```

### Example 3: Thermostat with Constraint Validation

```typescript
import type { API, Logger, MatterRequests } from 'homebridge'

import { getMatter } from '../utils.js'
import { BaseMatterAccessory } from './BaseMatterAccessory.js'

export class ThermostatAccessory extends BaseMatterAccessory {
  private readonly MIN_TEMP = 10 // 10°C
  private readonly MAX_TEMP = 30 // 30°C

  constructor(api: API, log: Logger) {
    const matter = getMatter(api)
    super(api, log, {
      UUID: matter.uuid.generate('my-thermostat'),
      displayName: 'Climate Control',
      deviceType: matter.deviceTypes.Thermostat,
      serialNumber: 'THERMO-001',
      manufacturer: 'My Company',
      model: 'Smart Thermostat',

      clusters: {
        thermostat: {
          externalMeasuredIndoorTemperature: 2000, // 20.00°C
          occupiedHeatingSetpoint: 2100, // 21.00°C
          occupiedCoolingSetpoint: 2400, // 24.00°C
          systemMode: matter.types.Thermostat.SystemMode.Auto,
          minHeatSetpointLimit: this.MIN_TEMP * 100,
          maxHeatSetpointLimit: this.MAX_TEMP * 100,
          minCoolSetpointLimit: this.MIN_TEMP * 100,
          maxCoolSetpointLimit: this.MAX_TEMP * 100
        }
      },

      handlers: {
        thermostat: {
          occupiedHeatingSetpointChange: async request =>
            this.handleSetHeating(request),
          occupiedCoolingSetpointChange: async request =>
            this.handleSetCooling(request)
        }
      }
    })
  }

  private async handleSetHeating(
    request: { occupiedHeatingSetpoint: number, oldOccupiedHeatingSetpoint: number }
  ): Promise<void> {
    const tempCelsius = request.occupiedHeatingSetpoint / 100

    // Validate temperature range
    if (tempCelsius < this.MIN_TEMP) {
      throw await matterStatusError('ConstraintError', 
        `Heating setpoint ${tempCelsius}°C is below minimum ${this.MIN_TEMP}°C`
      )
    }

    if (tempCelsius > this.MAX_TEMP) {
      throw await matterStatusError('ConstraintError', 
        `Heating setpoint ${tempCelsius}°C is above maximum ${this.MAX_TEMP}°C`
      )
    }

    try {
      await this.deviceAPI.setHeatingTarget(tempCelsius)
    } catch (error) {
      if (error.code === 'SENSOR_ERROR') {
        throw await matterStatusError('Failure', 'Temperature sensor malfunction')
      }
      throw await matterStatusError('Failure', 'Failed to set heating temperature')
    }
  }

  private async handleSetCooling(
    request: { occupiedCoolingSetpoint: number, oldOccupiedCoolingSetpoint: number }
  ): Promise<void> {
    const tempCelsius = request.occupiedCoolingSetpoint / 100

    // Validate temperature range
    if (tempCelsius < this.MIN_TEMP || tempCelsius > this.MAX_TEMP) {
      throw await matterStatusError('ConstraintError', 
        `Cooling setpoint ${tempCelsius}°C is outside valid range (${this.MIN_TEMP}-${this.MAX_TEMP}°C)`
      )
    }

    try {
      await this.deviceAPI.setCoolingTarget(tempCelsius)
    } catch (error) {
      throw await matterStatusError('Failure', 'Failed to set cooling temperature')
    }
  }
}
```

---

## Best Practices

### 1. **Be Specific**

Use the most specific error type that matches your condition:

```typescript
// ❌ Too generic
throw await matterStatusError('Failure', 'Error')

// ✅ Specific and helpful
throw await matterStatusError('Timeout', 'Device did not respond within 5 seconds')
```

### 2. **Provide Context**

Include details about what went wrong:

```typescript
// ❌ Not helpful
throw await matterStatusError('ConstraintError', 'Invalid value')

// ✅ Helpful
throw await matterStatusError('ConstraintError', 
  `Brightness ${level} is out of range (1-254)`
)
```

### 3. **Re-throw Matter Errors**

If your code might throw Matter errors, re-throw them as-is:

```typescript
try {
  await someOperation()
} catch (error) {
  // Re-throw Matter errors without wrapping
  if (await isMatterStatusError(error)) {
    throw error
  }

  // Wrap other errors
  throw await matterStatusError('Failure', 'Operation failed')
}
```

### 4. **Handle Timeouts**

Always set timeouts for network operations:

```typescript
const controller = new AbortController()
const timeoutId = setTimeout(() => controller.abort(), 5000)

try {
  await fetch(url, { signal: controller.signal })
  clearTimeout(timeoutId)
} catch (error) {
  if (error.name === 'AbortError') {
    throw await matterStatusError('Timeout', 'Request timed out after 5 seconds')
  }
  throw error
}
```

### 5. **Validate Before Acting**

Validate inputs before calling device APIs:

```typescript
// Validate first
if (value < min || value > max) {
  throw await matterStatusError('ConstraintError', 
    `Value ${value} is out of range (${min}-${max})`
  )
}

// Then execute (no validation error wasted API call)
await myDeviceAPI.setValue(value)
```

### 6. **Log Errors**

Log errors for debugging while still throwing them. The example plugin ships a small `parseError` utility ([`src/utils.ts`](https://github.com/homebridge-plugins/homebridge-matter/blob/latest/src/utils.ts)) that flattens an unknown error into a one-line `message at <stack frame>` string — useful for keeping logs scannable without losing the throw site:

```typescript
import { parseError } from '../utils.js'

try {
  await deviceAPI.doSomething()
} catch (error) {
  this.logError(`failed to execute command: ${parseError(error)}`)
  throw await matterStatusError('Failure', 'Command failed')
}
```

`this.logError` (and the other `logInfo` / `logDebug` / `logWarn` helpers on `BaseMatterAccessory`) automatically prefix output with the device's `displayName`, so the line above ends up as `[My Light] failed to execute command: Network unreachable at fetch (...)`.

### 7. **Use TypeScript**

TypeScript ensures you're using the correct error types:

```typescript
// TypeScript will autocomplete available error types
throw await matterStatusError('', ...) // Busy | Timeout | Failure | etc.
```

### 8. **Test Error Scenarios**

Test that your error handling works correctly:

```typescript
// In your device class, add a test method
public testTimeout(): void {
  throw await matterStatusError('Timeout', 'Test timeout error')
}

// Then trigger it via a command to verify the Home app shows the error
// and the accessory stays online
```

---

## Summary

### Key Takeaways

**Automatic Protection:**
- ✅ **All handlers are automatically protected** - Your accessories won't crash
- ✅ **Any error becomes `Status.Failure`** if not a `MatterStatus` error
- ✅ **Error messages are preserved** - Original message included in failure
- ✅ **Using `MatterStatus` errors is optional** - But recommended for better UX

**Best Practices:**
- ✅ Use `MatterStatus` errors for specific error conditions
- ✅ Choose the most specific error type for your condition
- ✅ Provide helpful error messages with context
- ✅ Re-throw Matter errors without wrapping them
- ✅ Set timeouts for all network operations
- ✅ Validate inputs before calling device APIs
- ✅ Log errors for debugging
- ✅ Test error scenarios to ensure accessories stay online

**What Happens:**

| Your Handler Throws    | Homebridge Sends to Controller | Home App Shows      | Homebridge Logs                           |
|------------------------|--------------------------------|---------------------|-------------------------------------------|
| `matterStatusError('Timeout', ...)` | Status.Timeout (148)           | Spinner/⚠️ → Revert | "Device did not respond (Status.Timeout)" |
| `matterStatusError('Busy', ...)`    | Status.Busy (156)              | Spinner/⚠️ → Revert | "Device is busy (Status.Busy)"            |
| `new Error('Failed')`  | Status.Failure (1)             | Spinner/⚠️ → Revert | "Failed to <action>: Failed"              |
| Any other error        | Status.Failure (1)             | Spinner/⚠️ → Revert | "Failed to <action>: [error message]"     |
| Nothing (success)      | Success (0)                    | Updates normally ✅  | No error logged                           |

**Key Takeaway:** All errors result in the same Home app behavior (spinner/exclamation → revert to previous state), but using specific `MatterStatus` error types provides **better debugging information in your logs**.

Proper error handling keeps your Matter devices reliable, provides better user experience, and makes debugging easier!
