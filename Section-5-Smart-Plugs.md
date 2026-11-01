## Section 5: Smart Plugs/Actuators

Matter Specification § 5 - Devices that control power and fluid flow.

---

## On/Off Outlet

| Property                 | Value                                                                     |
|--------------------------|---------------------------------------------------------------------------|
| **Device Type**          | `api.matter?.deviceTypes.OnOffOutlet`                                     |
| **Description**          | A plug-in unit (smart plug) capable of being switched on or off.          |
| **Matter Specification** | § 5.1                                                                     |

### `OnOff` Cluster

Controls the power state of the outlet.

#### Attributes

| Attribute | Type    | Range/Values    | Description                      |
|-----------|---------|-----------------|----------------------------------|
| `onOff`   | boolean | `true`, `false` | Power state (true=on, false=off) |

#### Reading State

```typescript
const isOn = (await api.matter!.getAccessoryState(accessory.UUID, 'onOff'))?.onOff
```

<details>
<summary><strong>Handlers</strong></summary>

```typescript
handlers: {
  onOff: {
    /**
     * Called when user turns outlet ON via Home app
     */
    on: async () => {
      // Control your physical device
      await myOutletAPI.turnOn()
      // State automatically updated by Homebridge
    },

    /**
     * Called when user turns outlet OFF via Home app
     */
    off: async () => {
      // Control your physical device
      await myOutletAPI.turnOff()
      // State automatically updated by Homebridge
    },
  },
}
```

</details>

### Electrical Power & Energy Measurement

> **Homebridge ≥ 2.2.0**: declaring `electricalPowerMeasurement` and/or `electricalEnergyMeasurement` cluster state makes Homebridge auto-detect the clusters, add the `ElectricalSensor` device type (0x0510) to the endpoint and synthesize the mandatory accuracy metadata for you. Controllers that understand these clusters (e.g. Apple Home on iOS 27 or later) can then show live power draw and energy totals for the outlet.

All values use the raw Matter units: voltage in **millivolts**, current in **milliamps**, power in **milliwatts** and energy in **milliwatt-hours**. Setting a measurement to `null` means "no measurement available right now".

#### `ElectricalPowerMeasurement` Cluster

| Attribute       | Type             | Units | Description                          |
|-----------------|------------------|-------|--------------------------------------|
| `voltage`       | number \| null   | mV    | Supply voltage (e.g. `230_000` = 230 V) |
| `activeCurrent` | number \| null   | mA    | Current being drawn                  |
| `activePower`   | number \| null   | mW    | Power being drawn (e.g. `60_000` = 60 W) |

`powerMode`, `numberOfMeasurementTypes` and `accuracy` are mandatory in Matter but are synthesized with sensible defaults when omitted (power mode defaults to AC; accuracy is derived from the attributes you declare).

#### `ElectricalEnergyMeasurement` Cluster

The cluster's features (Imported/Exported × Cumulative/Periodic) are chosen from which attributes you declare — declaring only `cumulativeEnergyImported` gives you the most common shape: a meter reporting total imported energy.

| Attribute                  | Type                          | Description                        |
|----------------------------|-------------------------------|------------------------------------|
| `cumulativeEnergyImported` | `{ energy: number }` \| null  | Total energy consumed, in mWh      |
| `cumulativeEnergyExported` | `{ energy: number }` \| null  | Total energy exported, in mWh      |
| `periodicEnergyImported`   | `{ energy: number }` \| null  | Energy consumed in the last period |
| `periodicEnergyExported`   | `{ energy: number }` \| null  | Energy exported in the last period |

#### Declaring State

```typescript
clusters: {
  onOff: {
    onOff: false,
  },
  electricalPowerMeasurement: {
    voltage: 230_000, // 230 V
    activeCurrent: 0, // mA
    activePower: 0,   // mW
  },
  electricalEnergyMeasurement: {
    cumulativeEnergyImported: { energy: 0 }, // mWh
  },
},
```

#### Updating State

```typescript
// Power readings — update as often as your device reports them
await api.matter?.updateAccessoryState(uuid, 'electricalPowerMeasurement', {
  activePower: 60_000, // 60 W
  activeCurrent: 261,  // mA
})

// Energy totals — keep these to a sane cadence (roughly once a minute).
// Homebridge routes them through Matter.js's setMeasurement(), and every
// update emits a spec-required measurement event to subscribed controllers.
await api.matter?.updateAccessoryState(uuid, 'electricalEnergyMeasurement', {
  cumulativeEnergyImported: { energy: 123_456 }, // mWh
})
```

The example accessory in this plugin (`OnOffOutletAccessory`) demonstrates the full pattern by simulating a ~60 W load: power and current appear when the outlet turns on, a cumulative energy total accrues once a minute while it is on, and everything drops to zero when it turns off.
