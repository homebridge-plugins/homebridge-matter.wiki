## Custom Devices

Custom device examples demonstrating advanced patterns and use cases.

---

## Power Strip (4 Outlets)

| Property           | Value                                                                                                |
|--------------------|------------------------------------------------------------------------------------------------------|
| **Device Type**    | Custom multi-component device                                                                        |
| **Description**    | A power strip with 4 independently controllable outlets using Matter's composed device architecture. |
| **Implementation** | Uses the `parts` array to create separate Matter endpoints for each outlet                           |

### Overview

This example demonstrates how to create a composed device where multiple components (outlets) are grouped under a single parent accessory. In Apple Home, this appears as a **single accessory** that can optionally be expanded into separate tiles — the same behaviour as HAP/HomeKit multi-service accessories.

The parent uses `api.matter?.deviceTypes.BridgedNode` as a non-controllable container, and each component is a child endpoint added via the `parts` array.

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
  UUID: api.matter?.uuid.generate('power-strip'),
  displayName: 'Power Strip',
  deviceType: api.matter?.deviceTypes.BridgedNode,
  serialNumber: 'STRIP-001',
  manufacturer: 'Acme',
  model: 'Strip-3',
  context: {},

  // BridgedNode is a non-controllable container — no clusters or handlers on the parent.
  // All outlets are defined as child parts below.
  parts: [
    {
      id: 'outlet-1',
      displayName: 'Outlet 1',
      deviceType: api.matter?.deviceTypes.OnOffOutlet,
      clusters: { onOff: { onOff: false } },
      handlers: {
        onOff: {
          on: async (_args, context) => {
            log.info(`Turning on ${context?.partId}`)
            await myPowerStripAPI.setOutlet(context?.partId, true)
          },
          off: async (_args, context) => {
            log.info(`Turning off ${context?.partId}`)
            await myPowerStripAPI.setOutlet(context?.partId, false)
          },
        },
      },
    },
    {
      id: 'outlet-2',
      displayName: 'Outlet 2',
      deviceType: api.matter?.deviceTypes.OnOffOutlet,
      clusters: { onOff: { onOff: false } },
      handlers: {
        onOff: {
          on: async (_args, context) => {
            await myPowerStripAPI.setOutlet(context?.partId, true)
          },
          off: async (_args, context) => {
            await myPowerStripAPI.setOutlet(context?.partId, false)
          },
        },
      },
    },
    // Outlets 3-4 follow the same pattern...
  ],
}
```

> **Note:** In Apple Home, the child accessories inherit their name from the parent accessory's `displayName`, not from the individual part `displayName`. This is a HomeKit limitation. The part `displayName` is used in the Homebridge UI.

### Handler Context

Handlers receive **two** parameters: the command's request `args`, and a `context` object containing:
- `uuid` - The `UUID` of the accessory the command arrived on. For a part, this is the parent accessory's `UUID`
- `partId` - The ID of the part that triggered the handler (undefined for main accessory)

From Homebridge v2.5.1, the `context` is always passed, with `uuid` set, so one handler can serve several accessories or parts.

For commands that take no arguments (like `on` / `off`), `args` is empty — name it `_args` to acknowledge it. The `context` is the second parameter:

```typescript
handlers: {
  onOff: {
    on: async (_args, context) => {
      if (context?.partId) {
        log.info(`Part ${context.partId} turned on`)
        // Control specific outlet
      } else {
        log.info('Main outlet turned on')
        // Control main outlet
      }
    },
  },
}
```

For commands that take arguments (e.g. `levelControl.moveToLevelWithOnOff`), the first parameter is the typed request and the second is `context`:

```typescript
handlers: {
  levelControl: {
    moveToLevelWithOnOff: async (request, context) => {
      const { level, transitionTime } = request
      const partId = context?.partId
      // ...
    },
  },
}
```

### Updating Individual Outlet State

Use the `partId` parameter when updating the state for specific outlets:

```typescript
// Update outlet 1 - the parent has no onOff cluster, so always pass a part ID
await api.matter?.updateAccessoryState(
  uuid,
  api.matter?.clusterNames.OnOff,
  { onOff: true },
  'outlet-1' // Part ID
)

// Update outlet 2
await api.matter?.updateAccessoryState(
  uuid,
  api.matter?.clusterNames.OnOff,
  { onOff: true },
  'outlet-2' // Part ID
)

// Update outlet 3
await api.matter?.updateAccessoryState(
  uuid,
  api.matter?.clusterNames.OnOff,
  { onOff: true },
  'outlet-3' // Part ID
)
```

### Reading Individual Outlet State

Similarly, read state for specific outlets:

```typescript
// Read outlet 1 state
const outlet1State = await api.matter?.getAccessoryState(
  uuid,
  api.matter?.clusterNames.OnOff,
  'outlet-1' // Part ID
)
log.info(`Outlet 1: ${outlet1State?.onOff ? 'ON' : 'OFF'}`)

// Read outlet 2 state
const outlet2State = await api.matter?.getAccessoryState(
  uuid,
  api.matter?.clusterNames.OnOff,
  'outlet-2' // Part ID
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
