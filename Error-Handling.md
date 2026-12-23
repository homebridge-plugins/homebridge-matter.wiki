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

**What happens without specific errors:**
- The command still fails cleanly: Homebridge sends `Status.Failure` and the accessory stays online
- ❌ The controller is not told why it failed
- ❌ Your logs only show the plain error message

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
> - **Handlers that end in `Change` (thermostat and fan) are different.** The controller's write is already accepted when they run. If they throw, Homebridge logs the error and puts the old value back, and the controller does not get your status code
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
  if (api.matter!.status.isMatterProtocolError(error)) {
    throw error // Status.Timeout, Status.Busy, etc.
  }

  // Otherwise, wrap any other error as Status.Failure
  const message = error instanceof Error ? error.message : String(error)
  throw new StatusResponseError(`The onOff.on handler failed: ${message}`, Status.Failure)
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
- ✅ **Closures, valves, media, water heaters, EV chargers and energy management**: ClosureControl, ValveConfigurationAndControl, MediaPlayback, KeypadInput, the WaterHeater clusters, EnergyEvse, DeviceEnergyManagement

Handlers only run for clusters Homebridge has a behavior for. For any other cluster, Homebridge logs that the handlers "will be registered but may not be called".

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
// Logs: "Handler error for <accessory UUID>.onOff.on: [generic error message]"
// Status: Accessory stays online ✅

// Option 2: Using MatterStatus errors (recommended)
handlers: {
  onOff: {
    on: async () => {
      try {
        await myDeviceAPI.turnOn()
      } catch (error) {
        if (error.code === 'TIMEOUT') {
          throw this.statusError('Timeout', 'Device did not respond')
        }
        throw this.statusError('Failure', 'Unknown error')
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

When your device API fails (network timeout, device offline, etc.), throwing a specific status error tells the controller why the command failed.

**Without error handling:**
```typescript
handlers: {
  onOff: {
    on: async () => {
      await myDeviceAPI.turnOn() // If this throws, Homebridge sends Status.Failure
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
        throw this.statusError('Timeout', 'Device did not respond')
      }
    }
  }
}
```

### 2. **Logging and Debugging**

**This is the primary benefit of using specific error types.** Clear error types make it easier to diagnose issues in your Homebridge logs:

- `this.statusError('Busy', ...)` → Concurrency issue (multiple commands at once)
- `this.statusError('Timeout', ...)` → Network/connection problem
- `this.statusError('ConstraintError', ...)` → Invalid value (out of range)
- `this.statusError('InvalidInState', ...)` → State conflict (e.g., trying to unlock when alarm is armed)

**Example log output:**
```
[Matter/Behaviors] Handler error for <accessory UUID>.onOff.on: StatusResponseError: Device did not respond within 5 seconds (Status.Timeout)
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
[Matter/Behaviors] Handler error for <accessory UUID>.onOff.on: Error: API returned 503 - Service Unavailable

// and sends the controller Status.Failure, with the message
// "The onOff.on handler failed: API returned 503 - Service Unavailable"
```

---

## Available Error Types

Raise these with the `this.statusError` helper described in
[Getting the Error Classes](#getting-the-error-classes):

### `this.statusError('Busy', ...)`

**Status Code:** 156 (Busy)
**When to use:** Device cannot handle the request because it's processing another operation

**Example:**
```typescript
throw this.statusError('Busy', 'Device is processing another command')
```

---

### `this.statusError('Timeout', ...)`

**Status Code:** 148 (Timeout)
**When to use:** Operation timed out waiting for device response

**Example:**
```typescript
throw this.statusError('Timeout', 'Device did not respond within 5 seconds')
```

---

### `this.statusError('ConstraintError', ...)`

**Status Code:** 135 (ConstraintError)
**When to use:** Value is out of range or doesn't meet constraints

**Example:**
```typescript
throw this.statusError('ConstraintError', 'Brightness must be between 0-100')
```

---

### `this.statusError('InvalidAction', ...)`

**Status Code:** 128 (InvalidAction)
**When to use:** Command is malformed or has invalid field values

**Example:**
```typescript
throw this.statusError('InvalidAction', 'Invalid color value provided')
```

---

### `this.statusError('InvalidInState', ...)`

**Status Code:** 203 (InvalidInState)
**When to use:** Current operational state prevents the requested operation

**Example:**
```typescript
throw this.statusError('InvalidInState', 'Cannot unlock door while alarm is armed')
```

---

### `this.statusError('Failure', ...)`

**Status Code:** 1 (Failure)
**When to use:** Generic failure when no specific error applies

**Example:**
```typescript
throw this.statusError('Failure', 'Device returned an error')
```

---

### `this.statusError('ResourceExhausted', ...)`

**Status Code:** 137 (ResourceExhausted)
**When to use:** Device has insufficient resources to handle the request

**Example:**
```typescript
throw this.statusError('ResourceExhausted', 'Maximum number of scenes reached')
```

---

### `this.statusError('PermissionDenied', ...)`

**Status Code:** 126 (UnsupportedAccess)
**When to use:** Access control prevents the operation

**Example:**
```typescript
throw this.statusError('PermissionDenied', 'User does not have permission to unlock')
```

---

### `this.statusError('NotFound', ...)`

**Status Code:** 139 (NotFound)
**When to use:** Requested resource or entity doesn't exist

**Example:**
```typescript
throw this.statusError('NotFound', 'Scene not found')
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

The error classes live on `api.matter.status`, alongside `uuid`, `deviceTypes` and `clusters`:

```typescript
throw new api.matter!.status.Busy('Device is processing another command')
```

> [!IMPORTANT]
> **Requires Homebridge v2.3.0 or later.**
>
> **Do not import `MatterStatus` from the `homebridge` package.** It is a **value**, not a type,
> so that import makes Node resolve the `homebridge` package the moment your file is loaded.
>
> On setups that keep Homebridge in a different directory tree from the plugins — Jeedom and
> other custom installs — Node cannot resolve it, the import throws, and because the platform
> imports every accessory file at startup, **the entire plugin fails to load**. Not just the one
> accessory that wanted the error class. This is what happened in
> [homebridge-matter#5](https://github.com/homebridge-plugins/homebridge-matter/issues/5).
>
> Reading the classes off the `api` object your plugin already holds has no such problem.

This plugin wraps that in a small helper, so accessories can write `this.statusError(...)`:

```typescript
// utils.ts
export type MatterStatusKind
  = | 'Busy'
    | 'ConstraintError'
    | 'Failure'
    | 'InvalidAction'
    | 'InvalidInState'
    | 'NotFound'
    | 'PermissionDenied'
    | 'ResourceExhausted'
    | 'Timeout'

/** Build a Matter protocol status error to throw from a cluster handler. */
export function matterStatusError(matter: MatterAPI, kind: MatterStatusKind, message: string): Error {
  return new matter.status[kind](message)
}

// BaseMatterAccessory.ts — every accessory inherits this
protected statusError(kind: MatterStatusKind, message: string): Error {
  return matterStatusError(this.matter, kind, message)
}
```

Every example in this guide uses `this.statusError(...)`.

To test whether an error is a Matter protocol error, use the helper on the same object:

```typescript
if (api.matter!.status.isMatterProtocolError(error)) {
  // ...
}
```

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
            throw this.statusError('Timeout', 'Device did not respond')
          } else if (error.code === 'BUSY') {
            throw this.statusError('Busy', 'Device is processing another command')
          } else {
            throw this.statusError('Failure', 'Failed to turn on light')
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
        if (api.matter!.status.isMatterProtocolError(error)) {
          throw error
        }

        // Otherwise wrap in generic error
        throw this.statusError('Failure', 'Failed to set brightness')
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
        throw this.statusError('Failure', 'Device API returned error')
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
        throw this.statusError('ConstraintError', 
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
        throw this.statusError('InvalidInState', 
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
          throw this.statusError('Timeout', 'Device did not respond within 5 seconds')
        }
        throw this.statusError('Failure', 'Network error')
      }
    }
  }
}
```

---

## Examples

### Example 1: Light with Timeout Handling

```typescript
import type { API, Logger, MatterRequests } from 'homebridge'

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
      firmwareRevision: '1.0.0',
      hardwareRevision: '1.0.0',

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
          moveToLevelWithOnOff: async request => this.handleSetLevel(request)
        }
      }
    })
  }

  private async handleOn(): Promise<void> {
    try {
      const response = await this.apiCall('/light/on', { timeout: 5000 })

      if (!response.success) {
        if (response.code === 'BUSY') {
          throw this.statusError('Busy', 'Light is processing another command')
        }
        throw this.statusError('Failure', 'Failed to turn on light')
      }
    } catch (error) {
      // Re-throw Matter errors as-is
      if (this.matter.status.isMatterProtocolError(error)) {
        throw error
      }

      // Handle timeout
      if (error.code === 'ETIMEDOUT') {
        throw this.statusError('Timeout', 'Light did not respond within 5 seconds')
      }

      // Generic error
      throw this.statusError('Failure', 'Network error while turning on light')
    }
  }

  private async handleOff(): Promise<void> {
    try {
      await this.apiCall('/light/off', { timeout: 5000 })
    } catch (error) {
      if (this.matter.status.isMatterProtocolError(error)) {
        throw error
      }
      if (error.code === 'ETIMEDOUT') {
        throw this.statusError('Timeout', 'Light did not respond')
      }
      throw this.statusError('Failure', 'Failed to turn off light')
    }
  }

  private async handleSetLevel(request: MatterRequests.MoveToLevel): Promise<void> {
    const { level } = request

    // Validate level
    if (level < 1 || level > 254) {
      throw this.statusError('ConstraintError', 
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
      if (this.matter.status.isMatterProtocolError(error)) {
        throw error
      }
      throw this.statusError('Failure', 'Failed to set brightness')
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
      firmwareRevision: '1.0.0',
      hardwareRevision: '1.0.0',

      clusters: {
        doorLock: {
          lockState: matter.types.DoorLock.LockState.Locked,
          lockType: matter.types.DoorLock.LockType.DeadBolt,
          actuatorEnabled: true,
          operatingMode: matter.types.DoorLock.OperatingMode.Normal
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
      throw this.statusError('InvalidInState', 
        'Lock is in maintenance mode'
      )
    }

    try {
      await this.deviceAPI.lock()
    } catch (error) {
      if (error.code === 'JAMMED') {
        throw this.statusError('Failure', 'Lock mechanism is jammed')
      }
      throw this.statusError('Failure', 'Failed to lock door')
    }
  }

  private async handleUnlock(): Promise<void> {
    // Check if alarm is armed
    if (this.alarmArmed) {
      throw this.statusError('InvalidInState', 
        'Cannot unlock door while security alarm is armed'
      )
    }

    // Check maintenance mode
    if (this.maintenanceMode) {
      throw this.statusError('InvalidInState', 
        'Lock is in maintenance mode'
      )
    }

    try {
      await this.deviceAPI.unlock()
    } catch (error) {
      if (error.code === 'LOW_BATTERY') {
        throw this.statusError('Failure', 'Battery too low to unlock')
      }
      if (error.code === 'JAMMED') {
        throw this.statusError('Failure', 'Lock mechanism is jammed')
      }
      throw this.statusError('Failure', 'Failed to unlock door')
    }
  }
}
```

### Example 3: Thermostat with Constraint Validation

```typescript
import type { API, Logger, MatterRequests } from 'homebridge'

import { getMatter } from '../utils.js'
import { BaseMatterAccessory } from './BaseMatterAccessory.js'

// Outside the class, as `this` cannot be used before super() has run
const MIN_TEMP = 10 // lowest heating setpoint, 10°C
const MAX_TEMP = 30 // highest heating setpoint, 30°C
const MIN_COOL_TEMP = 16 // lowest cooling setpoint, 16°C
const MAX_COOL_TEMP = 32 // highest cooling setpoint, 32°C

export class ThermostatAccessory extends BaseMatterAccessory {
  constructor(api: API, log: Logger) {
    const matter = getMatter(api)
    super(api, log, {
      UUID: matter.uuid.generate('my-thermostat'),
      displayName: 'Climate Control',
      deviceType: matter.deviceTypes.Thermostat,
      serialNumber: 'THERMO-001',
      manufacturer: 'My Company',
      model: 'Smart Thermostat',
      firmwareRevision: '1.0.0',
      hardwareRevision: '1.0.0',

      clusters: {
        thermostat: {
          externalMeasuredIndoorTemperature: 2000, // 20.00°C
          occupiedHeatingSetpoint: 2100, // 21.00°C
          occupiedCoolingSetpoint: 2400, // 24.00°C
          systemMode: matter.types.Thermostat.SystemMode.Auto,
          controlSequenceOfOperation: 4, // cooling and heating

          // ⚠️ Declaring both setpoints turns on Auto mode, and in Auto mode the
          // deadband applies to the LIMITS as well as the setpoints. Undeclared,
          // that deadband is 2.0°C, so the highest cooling limit sits 2°C
          // above the heating one here. The lowest is 16°C, the lowest that
          // Matter allows for cooling.
          // See the HVAC page for the full rule.
          minHeatSetpointLimit: MIN_TEMP * 100,
          maxHeatSetpointLimit: MAX_TEMP * 100,
          minCoolSetpointLimit: MIN_COOL_TEMP * 100,
          maxCoolSetpointLimit: MAX_COOL_TEMP * 100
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
    if (tempCelsius < MIN_TEMP) {
      throw this.statusError('ConstraintError', 
        `Heating setpoint ${tempCelsius}°C is below minimum ${MIN_TEMP}°C`
      )
    }

    if (tempCelsius > MAX_TEMP) {
      throw this.statusError('ConstraintError', 
        `Heating setpoint ${tempCelsius}°C is above maximum ${MAX_TEMP}°C`
      )
    }

    try {
      await this.deviceAPI.setHeatingTarget(tempCelsius)
    } catch (error) {
      if (error.code === 'SENSOR_ERROR') {
        throw this.statusError('Failure', 'Temperature sensor malfunction')
      }
      throw this.statusError('Failure', 'Failed to set heating temperature')
    }
  }

  private async handleSetCooling(
    request: { occupiedCoolingSetpoint: number, oldOccupiedCoolingSetpoint: number }
  ): Promise<void> {
    const tempCelsius = request.occupiedCoolingSetpoint / 100

    // Validate temperature range
    if (tempCelsius < MIN_COOL_TEMP || tempCelsius > MAX_COOL_TEMP) {
      throw this.statusError('ConstraintError', 
        `Cooling setpoint ${tempCelsius}°C is outside valid range (${MIN_COOL_TEMP}-${MAX_COOL_TEMP}°C)`
      )
    }

    try {
      await this.deviceAPI.setCoolingTarget(tempCelsius)
    } catch (error) {
      throw this.statusError('Failure', 'Failed to set cooling temperature')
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
throw this.statusError('Failure', 'Error')

// ✅ Specific and helpful
throw this.statusError('Timeout', 'Device did not respond within 5 seconds')
```

### 2. **Provide Context**

Include details about what went wrong:

```typescript
// ❌ Not helpful
throw this.statusError('ConstraintError', 'Invalid value')

// ✅ Helpful
throw this.statusError('ConstraintError', 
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
  if (api.matter!.status.isMatterProtocolError(error)) {
    throw error
  }

  // Wrap other errors
  throw this.statusError('Failure', 'Operation failed')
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
    throw this.statusError('Timeout', 'Request timed out after 5 seconds')
  }
  throw error
}
```

### 5. **Validate Before Acting**

Validate inputs before calling device APIs:

```typescript
// Validate first
if (value < min || value > max) {
  throw this.statusError('ConstraintError', 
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
  throw this.statusError('Failure', 'Command failed')
}
```

`this.logError` (and the other `logInfo` / `logDebug` / `logWarn` helpers on `BaseMatterAccessory`) automatically prefix output with the device's `displayName`, so the line above ends up as `[My Light] failed to execute command: Network unreachable at fetch (...)`.

### 7. **Use TypeScript**

TypeScript ensures you're using the correct error types:

```typescript
// TypeScript will autocomplete available error types
throw this.statusError('', ...) // Busy | Timeout | Failure | etc.
```

### 8. **Test Error Scenarios**

Test that your error handling works correctly:

```typescript
// In your device class, add a test method
public testTimeout(): void {
  throw this.statusError('Timeout', 'Test timeout error')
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
- ✅ **Thermostat and fan `...Change` handlers** put the old value back instead, and the controller gets no status code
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
| `this.statusError('Timeout', ...)` | Status.Timeout (148)           | Spinner/⚠️ → Revert | "Handler error for ...: [your message]"   |
| `this.statusError('Busy', ...)`    | Status.Busy (156)              | Spinner/⚠️ → Revert | "Handler error for ...: [your message]"   |
| `new Error('Failed')`  | Status.Failure (1)             | Spinner/⚠️ → Revert | "Handler error for ...: Error: Failed"    |
| Any other error        | Status.Failure (1)             | Spinner/⚠️ → Revert | "Handler error for ...: [error message]"  |
| Nothing (success)      | Success (0)                    | Updates normally ✅  | No error logged                           |

This table is for commands. A thermostat or fan `...Change` handler that throws sends nothing to the controller - Homebridge logs the error and puts the old value back.

**Key Takeaway:** All errors result in the same Home app behavior (spinner/exclamation → revert to previous state), but using specific `MatterStatus` error types provides **better debugging information in your logs**.

Proper error handling keeps your Matter devices reliable, provides better user experience, and makes debugging easier!
