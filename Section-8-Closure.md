# Section 8: Closure Devices

Matter Specification § 8 - Locks and window coverings.

---

## Door Lock

| Property                 | Value                                                                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| **Device Type**          | `api.matter?.deviceTypes.DoorLock`                                                                                                             |
| **Description**          | A smart lock that can be locked and unlocked, optionally with PIN code support.                                                               |
| **Matter Specification** | § 8.1                                                                                                                                         |

### `DoorLock` Cluster

Controls door lock/unlock operations.

#### Attributes

| Attribute         | Type    | Range/Values | Description                                                 |
|-------------------|---------|--------------|-------------------------------------------------------------|
| `lockState`       | number  | 0-3          | Current lock state (see below)                              |
| `lockType`        | number  | 0-11         | Type of lock mechanism                                      |
| `actuatorEnabled` | boolean | true/false   | Whether lock actuator is enabled                            |
| `operatingMode`   | number  | 0-4          | Current operating mode                                      |

**Lock State Values**:

| Value | State           | Description                    |
|-------|-----------------|--------------------------------|
| 0     | NotFullyLocked  | Lock is not fully engaged      |
| 1     | Locked          | Lock is fully engaged          |
| 2     | Unlocked        | Lock is disengaged             |
| 3     | Unlatched       | Lock is disengaged and the latch is pulled |

**Lock Type Values** (common types):

| Value | Type       | Description          |
|-------|------------|----------------------|
| 0     | DeadBolt   | Standard deadbolt    |
| 1     | Magnetic   | Magnetic lock        |
| 2     | Other      | Other type           |

Access all lock types via `api.matter?.types.DoorLock.LockType`:

```typescript
api.matter?.types.DoorLock.LockType.DeadBolt
api.matter?.types.DoorLock.LockType.Magnetic
api.matter?.types.DoorLock.LockType.Mortise
// etc.
```

#### Reading State

```typescript
const lockState = (await api.matter!.getAccessoryState(accessory.UUID, 'doorLock'))?.lockState
const stateNames = ['NotFullyLocked', 'Locked', 'Unlocked', 'Unlatched']
log.info(`Lock state: ${stateNames[lockState]}`)
```

<details>
<summary><h4>Handlers</h4></summary>

```typescript
import type { MatterRequests } from 'homebridge'

handlers: {
  doorLock: {
    /**
     * Called when user locks the door via Home app
     */
    lockDoor: async (request?: MatterRequests.LockDoor) => {
      const pinCode = request?.pinCode  // Optional PIN code

      if (pinCode) {
        log.info(`Locking door with PIN: ${Buffer.from(pinCode).toString()}`)
      } else {
        log.info('Locking door')
      }

      await myLockAPI.lock()
      // State automatically updated by Homebridge
    },

    /**
     * Called when user unlocks the door via Home app
     */
    unlockDoor: async (request?: MatterRequests.UnlockDoor) => {
      const pinCode = request?.pinCode  // Optional PIN code

      if (pinCode) {
        log.info(`Unlocking door with PIN: ${Buffer.from(pinCode).toString()}`)
      } else {
        log.info('Unlocking door')
      }

      await myLockAPI.unlock()
      // State automatically updated by Homebridge
    },
  },
}
```

</details>

#### Updating State

```typescript
// Update lock state
async function updateLockState(state: 0 | 1 | 2) {
  await api.matter?.updateAccessoryState(
    uuid,
    api.matter?.clusterNames.DoorLock,
    { lockState: state }
  )

  const stateStr = ['NotFullyLocked', 'Locked', 'Unlocked', 'Unlatched'][state]
  log.info(`Lock state: ${stateStr}`)
}

// Example: Lock engaged
updateLockState(1) // Locked

// Example: Lock disengaged
updateLockState(2) // Unlocked
```

**Initial State**:

```typescript
clusters: {
  doorLock: {
    lockState: api.matter?.types.DoorLock.LockState.Unlocked,  // 2
    lockType: api.matter?.types.DoorLock.LockType.DeadBolt,    // 0
    actuatorEnabled: true,
    operatingMode: api.matter?.types.DoorLock.OperatingMode.Normal, // 0
  },
}
```

---

## Window Covering

| Property                 | Value                                                                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| **Device Type**          | `api.matter?.deviceTypes.WindowCovering`                                                                                                       |
| **Description**          | A motorised window covering with lift position control (e.g., blinds, shades, curtains).                                                      |
| **Matter Specification** | § 8.3                                                                                                                                         |

### `WindowCovering` Cluster

Controls the lift position (and optionally the tilt) of window coverings.

**IMPORTANT - Inverted Position Semantics**: The WindowCovering cluster uses **inverted percentage** values:
- `0` = Fully **open** (100% open)
- `10000` = Fully **closed** (0% open)

This is the opposite of intuitive expectation. You must convert between "open percentage" and Matter's "closed percentage" in both directions.

#### Attributes

| Attribute                           | Type   | Range/Values | Description                                                      |
|-------------------------------------|--------|--------------|------------------------------------------------------------------|
| `currentPositionLiftPercent100ths`  | number | 0-10000      | Current lift position (0=open, 10000=closed, in hundredths)      |
| `targetPositionLiftPercent100ths`   | number | 0-10000      | Target lift position (0=open, 10000=closed, in hundredths)       |
| `currentPositionTiltPercent100ths`  | number | 0-10000      | Current tilt angle (0=horizontal/open, 10000=vertical/closed) ¹  |
| `targetPositionTiltPercent100ths`   | number | 0-10000      | Target tilt angle (0=horizontal/open, 10000=vertical/closed) ¹   |

¹ Tilt attributes are only present on Venetian blinds with tilt control

#### Initial State

```typescript
clusters: {
  windowCovering: {
    targetPositionLiftPercent100ths: 5000,
    currentPositionLiftPercent100ths: 5000,
    // Venetian blinds also declare the two tilt positions:
    // targetPositionTiltPercent100ths: 5000,
    // currentPositionTiltPercent100ths: 5000,
    operationalStatus: { global: 0, lift: 0, tilt: 0 },
    endProductType: 0, // 0 = roller shade, 12 = interior Venetian blind
    configStatus: {
      operational: true,
      onlineReserved: true,
      liftMovementReversed: false,
      liftPositionAware: true,
      tiltPositionAware: false, // true for Venetian blinds with tilt
      liftEncoderControlled: true,
      tiltEncoderControlled: false,
    },
  },
},
```

> [!IMPORTANT]
> Homebridge adds the lift and tilt features from the position attributes you declare. Before v2.5.1 you also had to set `configStatus.liftPositionAware: true` (or `tiltPositionAware: true` for tilt) - without it, the position attributes did not exist.

#### Reading State

```typescript
// Read lift position (convert to open percentage)
const closedPercent100ths = (await api.matter!.getAccessoryState(accessory.UUID, 'windowCovering'))?.currentPositionLiftPercent100ths
const closedPercent = closedPercent100ths / 100
const openPercent = 100 - closedPercent // Invert!

log.info(`Blind is ${openPercent}% open`)

// Read tilt position (convert to degrees for Venetian blinds)
const tiltPercent100ths = (await api.matter!.getAccessoryState(accessory.UUID, 'windowCovering'))?.currentPositionTiltPercent100ths
const degrees = Math.round((tiltPercent100ths / 10000) * 90)
log.info(`Tilt angle: ${degrees}°`) // 0° = horizontal, 90° = vertical
```

**Value Conversions**:

```typescript
// Open percentage (0-100) to Matter value (0-10000)
function openPercentToMatter(openPercent: number): number {
  const closedPercent = 100 - openPercent // Invert!
  return Math.round(closedPercent * 100)
}

// Matter value (0-10000) to open percentage (0-100)
function matterToOpenPercent(value: number): number {
  const closedPercent = value / 100
  return 100 - closedPercent // Invert!
}

// Tilt degrees (0-90) to Matter value (0-10000)
function degreesToMatter(degrees: number): number {
  return Math.round((degrees / 90) * 10000)
}

// Matter value (0-10000) to tilt degrees (0-90)
function matterToDegrees(value: number): number {
  return Math.round((value / 10000) * 90)
}
```

<details>
<summary><h4>Handlers</h4></summary>

```typescript
import type { MatterRequests } from 'homebridge'

handlers: {
  windowCovering: {
    /**
     * Called when user adjusts lift position via Home app
     */
    goToLiftPercentage: async (request: MatterRequests.GoToLiftPercentage) => {
      const { liftPercent100thsValue } = request

      // Matter uses 0=open, 10000=closed, so invert to get open percentage
      const closedPercent = liftPercent100thsValue / 100
      const openPercent = 100 - closedPercent  // Invert!

      log.info(`Moving to ${openPercent}% open`)
      await myBlindAPI.setPosition(openPercent)
      // State automatically updated by Homebridge
    },

    /**
     * Called when user presses UP button in Home app
     */
    upOrOpen: async () => {
      log.info('Opening blind')
      await myBlindAPI.open()
      // Update state after physical device confirms
     await api.matter?.updateAccessoryState(
        uuid,
        api.matter?.clusterNames.WindowCovering,
        {
          currentPositionLiftPercent100ths: 0,  // 0 = fully open
          targetPositionLiftPercent100ths: 0,
        }
      )
    },

    /**
     * Called when user presses DOWN button in Home app
     */
    downOrClose: async () => {
      log.info('Closing blind')
      await myBlindAPI.close()
      // Update state after physical device confirms
     await api.matter?.updateAccessoryState(
        uuid,
        api.matter?.clusterNames.WindowCovering,
        {
          currentPositionLiftPercent100ths: 10000,  // 10000 = fully closed
          targetPositionLiftPercent100ths: 10000,
        }
      )
    },

    /**
     * Called when user presses STOP button in Home app
     */
    stopMotion: async () => {
      log.info('Stopping blind movement')
      await myBlindAPI.stop()
    },

    /**
     * Called when user adjusts tilt angle via Home app (Venetian blinds only)
     * Tilt is shown as 0-90° in Home app (0=horizontal, 90=vertical)
     */
    goToTiltPercentage: async (request: MatterRequests.GoToTiltPercentage) => {
      const { tiltPercent100thsValue } = request

      // Matter tilt: 0=horizontal/open (0°), 10000=vertical/closed (90°)
      const degrees = Math.round((tiltPercent100thsValue / 10000) * 90)

      log.info(`Tilting to ${degrees}°`)
      await myBlindAPI.setTiltAngle(degrees)
      // State automatically updated by Homebridge
    },
  },
}
```

</details>

#### Updating State

```typescript
// When your physical blind moves to a new position
async function updateBlindPosition(openPercent: number) {
  // Convert open percentage to Matter's closed percentage (0=open, 10000=closed)
  const closedPercent = 100 - openPercent // Invert!
  const value = Math.round(closedPercent * 100)

  await api.matter?.updateAccessoryState(
    uuid,
    api.matter?.clusterNames.WindowCovering,
    {
      currentPositionLiftPercent100ths: value,
      targetPositionLiftPercent100ths: value,
    }
  )

  log.info(`Lift position: ${openPercent}% open`)
}

// Example: Blind is 40% open
updateBlindPosition(40) // Sends value: 6000 to Matter (60% closed)

// Update tilt position (Flow B) for Venetian blinds
async function updateTiltPosition(degrees: number) {
  // Convert degrees (0-90) to Matter's tilt percentage (0=horizontal, 10000=vertical)
  const value = Math.round((degrees / 90) * 10000)

  await api.matter?.updateAccessoryState(
    uuid,
    api.matter?.clusterNames.WindowCovering,
    {
      currentPositionTiltPercent100ths: value,
      targetPositionTiltPercent100ths: value,
    }
  )

  log.info(`Tilt position: ${degrees}°`)
}
```
