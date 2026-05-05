## Advanced Patterns

This guide covers advanced patterns and custom accessory implementations for complex device scenarios within the Homebridge Matter API. These patterns go beyond standard single-service Matter devices and demonstrate how to manage multi-component devices, composed device architectures, and sophisticated state management.

Use these patterns when you need to:
- Create devices with multiple independently controllable components
- Build complex devices that combine multiple functionalities
- Implement custom accessory behaviours not covered by standard device types
- Manage state synchronisation across multiple endpoints

---

## Custom Accessories and Advanced Patterns

This section covers advanced patterns and custom accessory implementations that go beyond the standard single-service Matter devices. These examples demonstrate how to manage more complex device scenarios within the current Homebridge Matter API.

### Multi-Component Devices (Power Strip Example)

The Power Strip example demonstrates how to create a device with multiple independently controllable components (4 outlets) using Matter's composed device architecture.

**Matter Composed Devices (Similar to HAP Multi-Service Accessories)**:
- **HAP/HomeKit**: Multiple services (e.g., four outlets) can appear as a **single tile** in the Home app with the "Show as Separate Tiles" toggle
- **Matter**: Uses composed devices to achieve the same result. Parts are added as sub-endpoints of a `BridgedNode` parent, and Apple Home presents them as a **single accessory** that can be expanded into separate tiles

The Homebridge Matter API supports composed devices through the `parts` array. The parent accessory uses `api.matter?.deviceTypes.BridgedNode` as a non-controllable container, and each part becomes a child endpoint.

#### Implementation Pattern

Located in `src/devices/custom/PowerStripAccessory.ts`, this example shows:

1. **Parts Definition**: Using the `parts` array to create independent Matter endpoints
2. **Handler Context**: Using the `context` parameter to identify which part triggered the handler
3. **Individual Control**: Each part has its own handlers that receive the `partId` in context
4. **Master Control**: Main accessory handlers can control all parts simultaneously
5. **State Updates**: Updating state for specific parts using the optional `partId` parameter

#### Basic Structure with Parts

<details>
<summary>Click to expand full example code</summary>

```typescript
import type { API, Logger } from 'homebridge'

import { getMatter } from '../../utils.js'
import { BaseMatterAccessory } from '../BaseMatterAccessory.js'

export class PowerStripAccessory extends BaseMatterAccessory {
  constructor(api: API, log: Logger) {
    const matter = getMatter(api)
    super(api, log, {
      UUID: matter.uuid.generate('POWER-STRIP-001'),
      displayName: 'Power Strip',
      deviceType: matter.deviceTypes.BridgedNode,
      serialNumber: 'POWER-STRIP-001',
      manufacturer: 'Homebridge Matter',
      model: 'HB-MATTER-POWER-STRIP-4X',
      firmwareRevision: '2.0.0',
      hardwareRevision: '1.0.0',

      // BridgedNode is a non-controllable container for composed devices.
      // No clusters or handlers on the parent — only the child parts below.
      // In Apple Home, the parts appear as a single accessory that can be
      // expanded into separate tiles.
      parts: [
        {
          id: 'outlet-1',
          displayName: 'Outlet 1',
          deviceType: matter.deviceTypes.OnOffOutlet,
          clusters: {
            onOff: { onOff: false },
          },
          handlers: {
            onOff: {
              on: async (_args, context) => this.handleOutletOn(context?.partId || 'outlet-1'),
              off: async (_args, context) => this.handleOutletOff(context?.partId || 'outlet-1'),
            },
          },
        },
        // Outlets 2-4 follow the same pattern...
      ],
    })
  }
}
```

</details>

#### Handler Context for Parts

When a handler is called from a part, it receives context information identifying which part triggered it:

```typescript
// Part handler receives context with partId
private async handleOutletOn(partId: string): Promise<void> {
  const outletNumber = this.getOutletNumber(partId) // Extract number from 'outlet-1'
  this.logInfo(`Outlet ${outletNumber} turned ON`)

  // Send command to actual hardware
  await myPowerStripAPI.turnOnOutlet(outletNumber)
}
```

#### Controlling Individual Outlets

The power strip provides methods to control each outlet independently:

```typescript
// In your plugin code
const powerStrip = new PowerStripAccessory(this.api, this.log)

// Turn on outlet 2
await powerStrip.turnOnOutlet(2)

// Turn off outlet 4
await powerStrip.turnOffOutlet(4)

// Toggle outlet 1
await powerStrip.toggleOutlet(1)
```

**Method Signature:**
```typescript
public async turnOnOutlet(outletNumber: 1 | 2 | 3 | 4): Promise<void>
public async turnOffOutlet(outletNumber: 1 | 2 | 3 | 4): Promise<void>
public async toggleOutlet(outletNumber: 1 | 2 | 3 | 4): Promise<void>
```

#### Getting Outlet State

You can query the current state of any outlet using the Matter API with the `partId` parameter:

```typescript
// Get state of a specific outlet
const isOutlet2On = await powerStrip.getOutletState(2)
console.log(`Outlet 2 is ${isOutlet2On ? 'ON' : 'OFF'}`)

// Get all outlet states
const allStates = await powerStrip.getAllOutletStates()
console.log('All outlet states:', allStates)
// Output: { outlet1: true, outlet2: false, outlet3: true, outlet4: false }
```

**Method Signatures:**
```typescript
public async getOutletState(outletNumber: 1 | 2 | 3 | 4): Promise<boolean>
public async getAllOutletStates(): Promise<Record<string, boolean>>
```

<details>
<summary>Implementation Detail</summary>

```typescript
public async getOutletState(outletNumber: 1 | 2 | 3 | 4): Promise<boolean> {
  const partId = `outlet-${outletNumber}`

  // Get state for specific part using partId parameter
  const state = await this.matter.getAccessoryState(
    this.uuid,
    this.matter.clusterNames.OnOff,
    partId
  )

  return state?.onOff === true
}
```

</details>

#### Updating State from External Sources

When outlet states change externally (via physical buttons, API, or another controller), use these methods to sync the state:

```typescript
// Update a single outlet state
powerStrip.updateOutletStateFromExternal(3, true) // Outlet 3 turned on externally

// Update all outlet states at once
powerStrip.updateAllOutletStatesFromExternal({
  outlet1: true,
  outlet2: false,
  outlet3: true,
  outlet4: false,
})
```

**Method Signatures:**
```typescript
public updateOutletStateFromExternal(outletNumber: 1 | 2 | 3 | 4, isOn: boolean): void
public updateAllOutletStatesFromExternal(states: {
  outlet1: boolean
  outlet2: boolean
  outlet3: boolean
  outlet4: boolean
}): void
```

<details>
<summary>Implementation Detail</summary>

```typescript
public updateOutletStateFromExternal(outletNumber: 1 | 2 | 3 | 4, isOn: boolean): void {
  const partId = `outlet-${outletNumber}`

  // Update specific part state using partId parameter
  this.updateState(this.matter.clusterNames.OnOff, { onOff: isOn }, partId)
}
```

</details>

#### Complete Usage Example

<details>
<summary>Click to expand full integration example</summary>

```typescript
import { PowerStripAccessory } from './devices/custom/PowerStripAccessory'

class MyPowerStripPlugin {
  private powerStrip: PowerStripAccessory

  async initialize() {
    // Create the power strip accessory
    this.powerStrip = new PowerStripAccessory(this.api, this.log)

    // Register it with Homebridge (assumes the platform has gated on isMatterEnabled)
    await this.api.matter!.registerPlatformAccessories(PLUGIN_NAME, PLATFORM_NAME, [
      this.powerStrip.toAccessory(),
    ])

    // Set up polling to monitor external state changes
    this.startMonitoring()
  }

  // Monitor external API for state changes
  private startMonitoring() {
    setInterval(async () => {
      try {
        // Fetch current state from your device's API
        const deviceState = await myPowerStripAPI.getOutletStates()

        // Update each outlet based on external state
        for (let i = 1; i <= 4; i++) {
          const outletNumber = i as 1 | 2 | 3 | 4
          const currentState = await this.powerStrip.getOutletState(outletNumber)
          const externalState = deviceState[`outlet${i}`]

          // Only update if state changed
          if (currentState !== externalState) {
            this.powerStrip.updateOutletStateFromExternal(outletNumber, externalState)
          }
        }
      } catch (error) {
        this.log.error('Failed to fetch outlet states:', error)
      }
    }, 5000) // Poll every 5 seconds
  }

  // Example: Control outlet from your plugin logic
  async handleWebhook(outlet: number, state: boolean) {
    try {
      // Control the physical device
      await myPowerStripAPI.setOutlet(outlet, state)

      // Update the Matter accessory state
      if (state) {
        await this.powerStrip.turnOnOutlet(outlet as 1 | 2 | 3 | 4)
      } else {
        await this.powerStrip.turnOffOutlet(outlet as 1 | 2 | 3 | 4)
      }
    } catch (error) {
      this.log.error(`Failed to control outlet ${outlet}:`, error)
      throw error
    }
  }
}
```

</details>

#### State Persistence

The power strip automatically persists outlet states using the `context` object:

- States are saved automatically when outlets are controlled
- States are restored when Homebridge restarts
- The `context` object is accessible for custom data storage

```typescript
// Context is automatically saved with outlet states
context: {
  outlets: {
    outlet1: { isOn: true },
    outlet2: { isOn: false },
    outlet3: { isOn: true },
    outlet4: { isOn: false },
  },
  // You can add custom data here too
  customData: 'your data'
}
```

#### Master Control Behaviour

The power strip's main accessory provides a master on/off control to control all outlets simultaneously:

- **Master ON**: Turns all four outlet parts ON
- **Master OFF**: Turns all four outlet parts OFF

<details>
<summary>Implementation example</summary>

```typescript
private async handleMasterOn(): Promise<void> {
  this.logInfo('Master ON - turning on all outlets.')

  // Update each outlet's state
  for (let i = 1; i <= 4; i++) {
    const partId = `outlet-${i}`
    this.updateState(this.matter.clusterNames.OnOff, { onOff: true }, partId)
  }

  // Control your physical device
  // await myPowerStripAPI.turnOnAllOutlets()
}
```

</details>

#### Composed Device Behaviour

**How Parts Appear in Apple Home:**

Parts are added as sub-endpoints of a `BridgedNode` parent, creating a true composed device. In Apple Home, this appears as a **single accessory** that can optionally be expanded into separate tiles using the "Show as Separate Tiles" option — the same behaviour as HAP/HomeKit multi-service accessories.

**Implementation Details:**
- The parent uses `api.matter?.deviceTypes.BridgedNode` as a non-controllable container
- Uses the `parts` array to create child endpoints under the parent
- Each part is a sub-endpoint with its own device type, clusters, and handlers
- Handler context provides `partId` to identify which part triggered the handler
- State updates support the optional `partId` parameter for part-specific updates
- All parts inherit manufacturer and model information from the parent accessory
- Parts information is cached and persists across Homebridge restarts

> **Note:** In Apple Home, the child accessories inherit their name from the parent accessory's `displayName`, not from the individual part `displayName`. This is a HomeKit limitation. The part `displayName` is used in the Homebridge UI.

**When to Use Parts:**
- Device has multiple independently controllable components (outlets, lights, zones, etc.)
- Each component should appear as a single combineable/splittable accessory in Apple Home
- Components share common metadata (manufacturer, model) but have independent state
- Examples: power strips, multi-zone speakers, combined devices (shade + light)

**Alternative Approaches:**
If you prefer a single tile with internal state management instead of separate endpoints, you can:
1. Use a single `MatterAccessory` without `parts`
2. Manage component states internally in your class
3. Provide custom methods for component control
4. Note: This won't provide separate Matter endpoints, just logical organisation within your code
