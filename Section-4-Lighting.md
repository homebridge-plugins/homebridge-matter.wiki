## Lighting Devices

This page provides detailed reference information for all Matter lighting device types supported by Homebridge Matter. Each device type includes its Matter specification, required clusters, attributes, and complete code examples with handlers.

Lighting devices range from simple on/off lights to advanced colour lights with full RGB and colour temperature control. Choose the device type that best matches your physical device's capabilities.

---

## On/Off Light

| Property                 | Value                                                  |
|--------------------------|--------------------------------------------------------|
| **Device Type**          | `api.matter?.deviceTypes.OnOffLight`                    |
| **Description**          | A lighting device capable of being switched on or off. |
| **Matter Specification** | § 4.1                                                  |

### `OnOff` Cluster

Controls the power state of the light.

#### Attributes

```typescript
// All OnOff cluster attributes via api.matter
const onOffAttrs = api.matter?.clusters.OnOff.attributes
console.log(Object.keys(onOffAttrs))
// Output: ['onOff', 'globalSceneControl', 'onTime', 'offWaitTime', 'startUpOnOff']
```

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
     * Called when user turns light ON via Home app
     */
    on: async () => {
      // Control your physical device
      await myLightAPI.turnOn()
      // State automatically updated by Homebridge
    },

    /**
     * Called when user turns light OFF via Home app
     */
    off: async () => {
      // Control your physical device
      await myLightAPI.turnOff()
      // State automatically updated by Homebridge
    },
  },
}
```

</details>

---

## Dimmable Light

| Property                 | Value                                                  |
|--------------------------|--------------------------------------------------------|
| **Device Type**          | `api.matter?.deviceTypes.DimmableLight`                 |
| **Description**          | A lighting device with on/off and brightness control.  |
| **Matter Specification** | § 4.2                                                  |

### `OnOff` Cluster

Controls the power state of the light.

#### Attributes

| Attribute | Type    | Range/Values    | Description                      |
|-----------|---------|-----------------|----------------------------------|
| `onOff`   | boolean | `true`, `false` | Power state (true=on, false=off) |

#### Reading State

```typescript
const isOn = (await api.matter!.getAccessoryState(accessory.UUID, 'onOff'))?.onOff
```

### `LevelControl` Cluster

Controls the brightness level of the light.

#### Attributes

```typescript
// All LevelControl cluster attributes via api.matter
const levelAttrs = api.matter?.clusters.LevelControl.attributes
console.log(Object.keys(levelAttrs))
// Output: ['currentLevel', 'remainingTime', 'minLevel', 'maxLevel', 'currentFrequency', ...]
```

| Attribute      | Type   | Range/Values | Description                                      |
|----------------|--------|--------------|--------------------------------------------------|
| `currentLevel` | number | 1-254        | Current brightness (1 = 0.4%, 254 = 100%)        |
| `minLevel`     | number | 1-254        | Minimum brightness level                         |
| `maxLevel`     | number | 1-254        | Maximum brightness level                         |
| `onLevel`      | number \| null | minLevel-maxLevel, or null | Brightness when turned on (null = keep the previous level) |

#### Reading State

```typescript
const level = (await api.matter!.getAccessoryState(accessory.UUID, 'levelControl'))?.currentLevel
const brightnessPercent = Math.round((level / 254) * 100)
```

<details>
<summary><strong>Handlers</strong></summary>

```typescript
handlers: {
  onOff: {
    on: async () => {
      log.info('[Dimmable Light] Turning ON')
      await myLightAPI.turnOn()
    },

    off: async () => {
      log.info('[Dimmable Light] Turning OFF')
      await myLightAPI.turnOff()
    },
  },

  levelControl: {
    /**
     * Called when user adjusts brightness via Home app
     * Also called when turning on with specific brightness
     */
    moveToLevelWithOnOff: async (request) => {
      const { level, transitionTime } = request
      const brightnessPercent = Math.round((level / 254) * 100)

      log.info(`[Dimmable Light] Setting brightness to ${brightnessPercent}%`)
      await myLightAPI.setBrightness(brightnessPercent, transitionTime)
    },
  },
}
```

</details>

**Turning the light on or off with a brightness change**: `moveToLevelWithOnOff` can also turn the light on or off, and your `on` and `off` handlers are not called for it. For example, when a light is off and you set it to 50%, your handler gets only the level, and should turn the light on at that level. If you add `moveToLevel` instead, then from Homebridge v2.6.0 your `on` or `off` handler is called after it.

**Brightness range**: `currentLevel` runs from 1 to 254. From Homebridge v2.6.0, if you register a light with a level outside its range, Homebridge uses the nearest allowed level and logs a warning. Before that, the accessory failed to register.

Some controllers dim with press-and-hold buttons instead, which send `move`, `step` and `stop` (or their `WithOnOff` versions). Add handlers for those if your light can do it. Homebridge v2.5.0 does not pass the `WithOnOff` versions to your handlers. From v2.5.1 it does, and they are optional: without one, the plain `move`, `step` or `stop` handler is called. With neither, your `moveToLevelWithOnOff` or `moveToLevel` handler is called with the new level. See the handler list in [Matter Types](Matter-Types#typed-handler-interfaces-clusterhandlermap).

---

## Colour Temperature Light

| Property                 | Value                                                                      |
|--------------------------|----------------------------------------------------------------------------|
| **Device Type**          | `api.matter?.deviceTypes.ColorTemperatureLight`                             |
| **Description**          | A lighting device with on/off, brightness, and colour temperature control. |
| **Matter Specification** | § 4.3                                                                      |

### `OnOff` Cluster

Controls the power state of the light.

#### Attributes

| Attribute | Type    | Range/Values    | Description                      |
|-----------|---------|-----------------|----------------------------------|
| `onOff`   | boolean | `true`, `false` | Power state (true=on, false=off) |

### `LevelControl` Cluster

Controls the brightness level of the light.

#### Attributes

| Attribute      | Type   | Range/Values | Description                                      |
|----------------|--------|--------------|--------------------------------------------------|
| `currentLevel` | number | 1-254        | Current brightness (1 = 0.4%, 254 = 100%)        |
| `minLevel`     | number | 1-254        | Minimum brightness level                         |
| `maxLevel`     | number | 1-254        | Maximum brightness level                         |

### `ColorControl` Cluster

Controls the colour temperature of the light.

#### Attributes

```typescript
// All ColorControl cluster attributes via api.matter
const colorAttrs = api.matter?.clusters.ColorControl.attributes
console.log(Object.keys(colorAttrs))
```

| Attribute                       | Type   | Range/Values | Description                                           |
|---------------------------------|--------|--------------|-------------------------------------------------------|
| `colorMode`                     | number | 0-2          | Current color mode (2 = Color Temperature)            |
| `colorTemperatureMireds`        | number | 147-454      | Color temp in mireds (reciprocal megakelvin)          |
| `colorTempPhysicalMinMireds`    | number | 147-500      | Coolest temperature supported (e.g., 147 = ~6800K)    |
| `colorTempPhysicalMaxMireds`    | number | 147-500      | Warmest temperature supported (e.g., 454 = ~2200K)    |

#### Reading State

```typescript
const mireds = (await api.matter!.getAccessoryState(accessory.UUID, 'colorControl'))?.colorTemperatureMireds
const kelvin = Math.round(1000000 / mireds)
```

#### Value Conversions

```typescript
// Kelvin to Mireds
const mireds = Math.round(1000000 / kelvin)

// Mireds to Kelvin
const kelvin = Math.round(1000000 / mireds)
```

<details>
<summary><strong>Handlers</strong></summary>

```typescript
handlers: {
  onOff: {
    on: async () => {
      log.info('[CCT Light] Turning ON')
      await myLightAPI.turnOn()
    },

    off: async () => {
      log.info('[CCT Light] Turning OFF')
      await myLightAPI.turnOff()
    },
  },

  levelControl: {
    moveToLevelWithOnOff: async (request) => {
      const { level } = request
      const brightnessPercent = Math.round((level / 254) * 100)

      log.info(`[CCT Light] Setting brightness to ${brightnessPercent}%`)
      await myLightAPI.setBrightness(brightnessPercent)
    },
  },

  colorControl: {
    /**
     * Called when user adjusts colour temperature via Home app
     */
    moveToColorTemperatureLogic: async (request) => {
      const { colorTemperatureMireds, transitionTime } = request
      const kelvin = Math.round(1000000 / colorTemperatureMireds)

      log.info(`[CCT Light] Setting color temp to ${kelvin}K (${colorTemperatureMireds} mireds)`)
      await myLightAPI.setColorTemperature(kelvin, transitionTime)
    },
  },
}
```

</details>

---

## Extended Colour Light

| Property                 | Value                                                                                               |
|--------------------------|-----------------------------------------------------------------------------------------------------|
| **Device Type**          | `api.matter?.deviceTypes.ExtendedColorLight`                                                         |
| **Description**          | A lighting device with on/off, brightness, colour (Hue/Saturation), and colour temperature control. |
| **Matter Specification** | § 4.4                                                                                               |

### `OnOff` Cluster

Controls the power state of the light.

#### Attributes

| Attribute | Type    | Range/Values    | Description                      |
|-----------|---------|-----------------|----------------------------------|
| `onOff`   | boolean | `true`, `false` | Power state (true=on, false=off) |

### `LevelControl` Cluster

Controls the brightness level of the light.

#### Attributes

| Attribute      | Type   | Range/Values | Description                                      |
|----------------|--------|--------------|--------------------------------------------------|
| `currentLevel` | number | 1-254        | Current brightness (1 = 0.4%, 254 = 100%)        |
| `minLevel`     | number | 1-254        | Minimum brightness level                         |
| `maxLevel`     | number | 1-254        | Maximum brightness level                         |

### `ColorControl` Cluster

Controls both colour (Hue/Saturation or XY) and colour temperature of the light.

When updating the state for Extended Colour Light (Flow B), always update the `colorMode` attribute along with the colour/temperature values to indicate which mode is active.

#### Attributes

| Attribute                       | Type   | Range/Values | Description                                           |
|---------------------------------|--------|--------------|-------------------------------------------------------|
| `colorMode`                     | number | 0-2          | Current color mode (0 = HS, 1 = XY, 2 = ColorTemp)    |
| `currentHue`                    | number | 0-254        | Current hue (maps to 0-360 degrees)                   |
| `currentSaturation`             | number | 0-254        | Current saturation (maps to 0-100%)                   |
| `currentX`                      | number | 0-65279      | CIE 1931 x coordinate (x = value / 65536)                                 |
| `currentY`                      | number | 0-65279      | CIE 1931 y coordinate (y = value / 65536)                                 |
| `colorTemperatureMireds`        | number | 147-454      | Color temp in mireds (when in ColorTemp mode)         |
| `colorTempPhysicalMinMireds`    | number | 147-500      | Coolest temperature supported                         |
| `colorTempPhysicalMaxMireds`    | number | 147-500      | Warmest temperature supported                         |

#### Reading State

```typescript
// Check current mode
const mode = (await api.matter!.getAccessoryState(accessory.UUID, 'colorControl'))?.colorMode
const ColorMode = api.matter?.types.ColorControl.ColorMode

if (mode === ColorMode.CurrentHueAndCurrentSaturation || mode === ColorMode.CurrentXAndCurrentY) {
  // Light is in color mode
  const hue = (await api.matter!.getAccessoryState(accessory.UUID, 'colorControl'))?.currentHue
  const sat = (await api.matter!.getAccessoryState(accessory.UUID, 'colorControl'))?.currentSaturation
} else if (mode === ColorMode.ColorTemperatureMireds) {
  // Light is in white/CCT mode
  const mireds = (await api.matter!.getAccessoryState(accessory.UUID, 'colorControl'))?.colorTemperatureMireds
  const kelvin = Math.round(1000000 / mireds)
}
```

<details>
<summary><strong>Handlers</strong></summary>

```typescript
handlers: {
  onOff: {
    on: async () => {
      log.info('[Extended Color Light] Turning ON')
      await myLightAPI.turnOn()
    },

    off: async () => {
      log.info('[Extended Color Light] Turning OFF')
      await myLightAPI.turnOff()
    },
  },

  levelControl: {
    moveToLevelWithOnOff: async (request) => {
      const { level } = request
      const brightnessPercent = Math.round((level / 254) * 100)

      log.info(`[Extended Color Light] Setting brightness to ${brightnessPercent}%`)
      await myLightAPI.setBrightness(brightnessPercent)
    },
  },

  colorControl: {
    /**
     * Called when user adjusts colour via XY coordinates in Home app
     */
    // Handler types are automatically inferred from ClusterHandlerMap
    moveToColorLogic: async (request) => {
      const { targetX, targetY, transitionTime } = request
      const xFloat = (targetX / 65536).toFixed(4)
      const yFloat = (targetY / 65536).toFixed(4)

      log.info(`[Extended Color Light] Setting XY color to (${xFloat}, ${yFloat})`)
      await myLightAPI.setColorXY(xFloat, yFloat, transitionTime)
    },

    /**
     * Called when user adjusts colour via Hue/Saturation in Home app
     */
    moveToHueAndSaturationLogic: async (request) => {
      const { hue, saturation, transitionTime } = request
      const hueDegrees = Math.round((hue / 254) * 360)
      const saturationPercent = Math.round((saturation / 254) * 100)

      log.info(`[Extended Color Light] Setting color to ${hueDegrees}°, ${saturationPercent}%`)
      await myLightAPI.setColorHS(hueDegrees, saturationPercent, transitionTime)
    },

    /**
     * Called when user adjusts colour temperature via Home app
     */
    moveToColorTemperatureLogic: async (request) => {
      const { colorTemperatureMireds, transitionTime } = request
      const kelvin = Math.round(1000000 / colorTemperatureMireds)

      log.info(`[Extended Color Light] Setting color temp to ${kelvin}K (${colorTemperatureMireds} mireds)`)
      await myLightAPI.setColorTemperature(kelvin, transitionTime)
    },
  },
}
```

</details>
