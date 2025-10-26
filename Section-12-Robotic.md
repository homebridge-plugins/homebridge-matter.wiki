## Appliances

This guide covers Matter device types for smart home appliances, including robotic vacuum cleaners.

---

## Robotic Vacuum Cleaner

| Property                 | Value                                                                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| **Device Type**          | `api.matter.deviceTypes.RoboticVacuumCleaner`                                                                                                 |
| **Description**          | A robotic vacuum cleaner with run modes, operational states, and cleaning modes.                                                              |
| **Matter Specification** | § 12.1                                                                                                                                        |

**IMPORTANT**: Robotic vacuum cleaners **must** be published on a dedicated Matter bridge using `api.matter.publishExternalAccessories()` for Apple Home compatibility.

#### `RvcRunMode` Cluster

Controls the vacuum's run mode (Idle, Cleaning, etc.).

#### Attributes

| Attribute        | Type   | Description                              |
|------------------|--------|------------------------------------------|
| `supportedModes` | array  | List of supported run modes              |
| `currentMode`    | number | Current run mode                         |

**Common Run Mode Tags**:

| Tag Value | Name     | Description                    |
|-----------|----------|--------------------------------|
| 16384     | Idle     | Vacuum is idle/docked          |
| 16385     | Cleaning | Vacuum is cleaning             |
| 16386     | Mapping  | Vacuum is mapping the space    |

#### `RvcCleanMode` Cluster

Controls the vacuum's cleaning mode (Vacuum, Mop, etc.).

#### Attributes

| Attribute        | Type   | Description                              |
|------------------|--------|------------------------------------------|
| `supportedModes` | array  | List of supported clean modes            |
| `currentMode`    | number | Current clean mode                       |

**Common Clean Mode Tags**:

| Tag Value | Name      | Description                    |
|-----------|-----------|--------------------------------|
| 16384     | DeepClean | Deep cleaning mode             |
| 16385     | Vacuum    | Vacuum only mode               |
| 16386     | Mop       | Mop only mode                  |

#### `RvcOperationalState` Cluster

Reports the vacuum's operational state and provides control commands.

#### Attributes

| Attribute              | Type   | Description                          |
|------------------------|--------|--------------------------------------|
| `operationalStateList` | array  | List of supported operational states |
| `operationalState`     | number | Current operational state ID         |

**Common Operational State IDs**:

| State ID | State   | Description                    |
|----------|---------|--------------------------------|
| 0        | Stopped | Vacuum is stopped              |
| 1        | Running | Vacuum is actively cleaning    |
| 2        | Paused  | Vacuum is paused               |
| 3        | Error   | Vacuum encountered an error    |

#### Reading State

```typescript
const runMode = accessory.clusters.rvcRunMode.currentMode
const cleanMode = accessory.clusters.rvcCleanMode.currentMode
const opState = accessory.clusters.rvcOperationalState.operationalState

const runModes = ['Idle', 'Cleaning']
const cleanModes = ['Vacuum', 'Mop']
const opStates = ['Stopped', 'Running', 'Paused', 'Error']

log.info(`Run: ${runModes[runMode]}, Clean: ${cleanModes[cleanMode]}, State: ${opStates[opState]}`)
```

<details>
<summary><h4>Handlers</h4></summary>

```typescript
import type { MatterRequests } from 'homebridge'

handlers: {
  rvcRunMode: {
    /**
     * Called when user changes run mode via Home app
     */
    changeToMode: async (request: MatterRequests.ChangeToMode) => {
      const { newMode } = request
      const modeStr = ['Idle', 'Cleaning'][newMode] || 'Unknown'

      log.info(`Changing run mode to: ${modeStr}`)
      await myVacuumAPI.setRunMode(newMode)
      // State automatically updated by Homebridge
    },
  },

  rvcCleanMode: {
    /**
     * Called when user changes clean mode via Home app
     */
    changeToMode: async (request: MatterRequests.ChangeToMode) => {
      const { newMode } = request
      const modeStr = ['Vacuum', 'Mop'][newMode] || 'Unknown'

      log.info(`Changing clean mode to: ${modeStr}`)
      await myVacuumAPI.setCleanMode(newMode)
      // State automatically updated by Homebridge
    },
  },

  rvcOperationalState: {
    /**
     * Called when user starts the vacuum
     */
    start: async () => {
      log.info('Starting vacuum')
      await myVacuumAPI.start()
      // Update state to Running (1)
      api.matter.updateAccessoryState(
        uuid,
        api.matter.clusterNames.RvcOperationalState,
        { operationalState: 1 }
      )
    },

    /**
     * Called when user pauses the vacuum
     */
    pause: async () => {
      log.info('Pausing vacuum')
      await myVacuumAPI.pause()
      // Update state to Paused (2)
      api.matter.updateAccessoryState(
        uuid,
        api.matter.clusterNames.RvcOperationalState,
        { operationalState: 2 }
      )
    },

    /**
     * Called when user stops the vacuum
     */
    stop: async () => {
      log.info('Stopping vacuum')
      await myVacuumAPI.stop()
      // Update state to Stopped (0)
      api.matter.updateAccessoryState(
        uuid,
        api.matter.clusterNames.RvcOperationalState,
        { operationalState: 0 }
      )
    },

    /**
     * Called when user resumes the vacuum
     */
    resume: async () => {
      log.info('Resuming vacuum')
      await myVacuumAPI.resume()
      // Update state to Running (1)
      api.matter.updateAccessoryState(
        uuid,
        api.matter.clusterNames.RvcOperationalState,
        { operationalState: 1 }
      )
    },
  },
}
```

</details>

#### Updating State

```typescript
// Update operational state
function updateOperationalState(state: number) {
  api.matter.updateAccessoryState(
    uuid,
    api.matter.clusterNames.RvcOperationalState,
    { operationalState: state }
  )

  const states = ['Stopped', 'Running', 'Paused', 'Error']
  log.info(`Operational state: ${states[state]}`)
}

// Update run mode
function updateRunMode(mode: number) {
  api.matter.updateAccessoryState(
    uuid,
    api.matter.clusterNames.RvcRunMode,
    { currentMode: mode }
  )

  const modes = ['Idle', 'Cleaning']
  log.info(`Run mode: ${modes[mode]}`)
}

// Update clean mode
function updateCleanMode(mode: number) {
  api.matter.updateAccessoryState(
    uuid,
    api.matter.clusterNames.RvcCleanMode,
    { currentMode: mode }
  )

  const modes = ['Vacuum', 'Mop']
  log.info(`Clean mode: ${modes[mode]}`)
}
```

**Initial State**:

```typescript
clusters: {
  rvcRunMode: {
    supportedModes: [
      { label: 'Idle', mode: 0, modeTags: [{ value: 16384 }] },
      { label: 'Cleaning', mode: 1, modeTags: [{ value: 16385 }] },
    ],
    currentMode: 0,  // Idle
  },
  rvcCleanMode: {
    supportedModes: [
      { label: 'Vacuum', mode: 0, modeTags: [{ value: 16385 }] },
      { label: 'Mop', mode: 1, modeTags: [{ value: 16386 }] },
    ],
    currentMode: 0,  // Vacuum
  },
  rvcOperationalState: {
    operationalStateList: [
      { operationalStateId: 0, operationalStateLabel: 'Stopped' },
      { operationalStateId: 1, operationalStateLabel: 'Running' },
      { operationalStateId: 2, operationalStateLabel: 'Paused' },
      { operationalStateId: 3, operationalStateLabel: 'Error' },
    ],
    operationalState: 0,  // Stopped
  },
}
```

**Publishing** (Required for Apple Home):

```typescript
// IMPORTANT: Robotic vacuums must be published externally
const accessories = [
  {
    uuid: api.matter.uuid.generate('robot-vacuum'),
    displayName: 'Robot Vacuum',
    deviceType: api.matter.deviceTypes.RoboticVacuumCleaner,
    // ... configuration
  }
]

// Use publishExternalAccessories instead of registerPlatformAccessories
api.matter.publishExternalAccessories(PLUGIN_NAME, accessories)

// This creates a dedicated Matter bridge with its own QR code
```
