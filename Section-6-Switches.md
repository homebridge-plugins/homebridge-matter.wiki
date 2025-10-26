## Section 6: Switches & Controllers

Matter Specification § 6 - Input devices and control interfaces.

---

## On/Off Switch

| Property                 | Value                                                                     |
|--------------------------|---------------------------------------------------------------------------|
| **Device Type**          | `api.matter.deviceTypes.OnOffSwitch`                                      |
| **Description**          | A switch capable of being switched on or off.                             |
| **Matter Specification** | § 6.1                                                                     |

### `OnOff` Cluster

Controls the power state of the switch.

#### Attributes

| Attribute | Type    | Range/Values    | Description                      |
|-----------|---------|-----------------|----------------------------------|
| `onOff`   | boolean | `true`, `false` | Power state (true=on, false=off) |

#### Reading State

```typescript
const isOn = accessory.clusters.onOff.onOff
```

<details>
<summary><h4>Handlers</h4></summary>

```typescript
handlers: {
  onOff: {
    /**
     * Called when user turns switch ON via Home app
     */
    on: async () => {
      // Control your physical device
      await mySwitchAPI.turnOn()
      // State automatically updated by Homebridge
    },

    /**
     * Called when user turns switch OFF via Home app
     */
    off: async () => {
      // Control your physical device
      await mySwitchAPI.turnOff()
      // State automatically updated by Homebridge
    },
  },
}
```

</details>
