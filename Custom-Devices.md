## Custom Devices

Custom device examples demonstrating advanced patterns and use cases.

---

## Power Strip (4 Outlets)

| Property                 | Value                                                                                                |
|--------------------------|------------------------------------------------------------------------------------------------------|
| **Device Type**          | Custom multi-component device                                                                        |
| **Description**          | A power strip with 4 independently controllable outlets using Matter's composed device architecture. |
| **Implementation**       | Uses the `parts` array to create separate Matter endpoints for each outlet                          |

### Overview

This example demonstrates how to create a multi-component device where each component (outlet) appears as a separate tile in the Home app and can be controlled independently.

**Important Note**: In Matter, each component (part) **always appears as a separate tile** in the Home app. This is different from HAP/HomeKit where multiple services can be toggled to appear as a single tile.

### Key Features

- 4 independently controllable outlets
- Each outlet has its own on/off state
- Each outlet appears as a separate tile in the Home app
- State management for each outlet
- Example of using `parts` array and `partId` parameter

### Implementation Pattern

**Basic Structure**:
```typescript
const powerStripAccessory = {
  uuid: api.matter.uuid.generate('power-strip'),
  displayName: 'Power Strip',
  deviceType: api.matter.deviceTypes.OnOffOutlet,

  // Main outlet (built-in to the accessory)
  clusters: {
    onOff: { onOff: false }
  },

  // Additional outlets (separate endpoints/parts)
  parts: [
    {
      partId: 'outlet-2',
      displayName: 'Power Strip Outlet 2',
      deviceType: api.matter.deviceTypes.OnOffOutlet,
      clusters: {
        onOff: { onOff: false }
      }
    },
    {
      partId: 'outlet-3',
      displayName: 'Power Strip Outlet 3',
      deviceType: api.matter.deviceTypes.OnOffOutlet,
      clusters: {
        onOff: { onOff: false }
      }
    },
    {
      partId: 'outlet-4',
      displayName: 'Power Strip Outlet 4',
      deviceType: api.matter.deviceTypes.OnOffOutlet,
      clusters: {
        onOff: { onOff: false }
      }
    }
  ],

  // Handlers for all outlets
  handlers: {
    onOff: {
      on: async (context) => {
        const outletId = context?.partId || '1'
        log.info(`Turning on outlet ${outletId}`)
        await myPowerStripAPI.setOutlet(outletId, true)
      },
      off: async (context) => {
        const outletId = context?.partId || '1'
        log.info(`Turning off outlet ${outletId}`)
        await myPowerStripAPI.setOutlet(outletId, false)
      }
    }
  }
}
```

### Handler Context

Handlers receive a `context` parameter that includes:
- `partId` - The ID of the part that triggered the handler (undefined for main accessory)

This allows you to determine which outlet was controlled:

```typescript
handlers: {
  onOff: {
    on: async (context) => {
      if (context?.partId) {
        log.info(`Part ${context.partId} turned on`)
        // Control specific outlet
      } else {
        log.info('Main outlet turned on')
        // Control main outlet
      }
    }
  }
}
```

### Updating Individual Outlet State

Use the `partId` parameter when updating the state for specific outlets:

```typescript
// Update main outlet (outlet 1)
api.matter.updateAccessoryState(
  uuid,
  api.matter.clusterNames.OnOff,
  { onOff: true }
)

// Update outlet 2
api.matter.updateAccessoryState(
  uuid,
  api.matter.clusterNames.OnOff,
  { onOff: true },
  'outlet-2'  // Part ID
)

// Update outlet 3
api.matter.updateAccessoryState(
  uuid,
  api.matter.clusterNames.OnOff,
  { onOff: true },
  'outlet-3'  // Part ID
)
```

### Reading Individual Outlet State

Similarly, read state for specific outlets:

```typescript
// Read main outlet state
const mainState = await api.matter.getAccessoryState(
  uuid,
  api.matter.clusterNames.OnOff
)
log.info(`Main outlet: ${mainState?.onOff ? 'ON' : 'OFF'}`)

// Read outlet 2 state
const outlet2State = await api.matter.getAccessoryState(
  uuid,
  api.matter.clusterNames.OnOff,
  'outlet-2'  // Part ID
)
log.info(`Outlet 2: ${outlet2State?.onOff ? 'ON' : 'OFF'}`)
```

### Complete Example

See the full implementation in:
- Source: `/src/devices/custom/PowerStripAccessory.ts`
- Platform registration: `/src/platform.ts`

### Use Cases

This pattern is useful for:
- Power strips with multiple outlets
- Multi-gang light switches
- Devices with multiple independent zones
- Any device where components need independent control
