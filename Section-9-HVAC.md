## HVAC Devices

This guide covers Matter device types for HVAC (Heating, Ventilation, and Air Conditioning) devices, including thermostats and fans.

The Matter spec files two related device types elsewhere: the room air conditioner is an appliance - see [Appliances (§13)](https://github.com/homebridge-plugins/homebridge-matter/wiki/Section-13-Appliances) - and the water heater is an energy device - see [Energy Devices (§14)](https://github.com/homebridge-plugins/homebridge-matter/wiki/Section-14-Energy).

---

## Thermostat

| Property                 | Value                                                                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| **Device Type**          | `api.matter?.deviceTypes.Thermostat`                                                                                                           |
| **Description**          | A thermostat with heating and/or cooling control, temperature setpoints, and system mode management.                                          |
| **Matter Specification** | § 9.1                                                                                                                                         |

#### `Thermostat` Cluster

Controls HVAC system mode and setpoints, and reports the current temperature.

#### Attributes

| Attribute                          | Type    | Range/Values | Description                                                        |
|------------------------------------|---------|--------------|--------------------------------------------------------------------|
| `localTemperature` ¹               | number  | -27315-32767 | Current temperature (hundredths of °C) - READ ONLY ²               |
| `externalMeasuredIndoorTemperature`| number  | -27315-32767 | Writable temperature for external sensors (hundredths of °C) ²     |
| `occupiedHeatingSetpoint`          | number  | 700-3000     | Target heating temperature when occupied (hundredths of °C)        |
| `occupiedCoolingSetpoint`          | number  | 1600-3200    | Target cooling temperature when occupied (hundredths of °C)        |
| `unoccupiedHeatingSetpoint` ³      | number  | 700-3000     | Target heating temperature when unoccupied (hundredths of °C)      |
| `unoccupiedCoolingSetpoint` ³      | number  | 1600-3200    | Target cooling temperature when unoccupied (hundredths of °C)      |
| `externallyMeasuredOccupancy` ³    | boolean | -            | Occupancy state from external sensor                               |
| `systemMode`                       | number  | 0-9          | Current system mode (0=Off, 1=Auto, 3=Cool, 4=Heat, etc.)          |
| `controlSequenceOfOperation`       | number  | 0-5          | Supported modes (2=Heating only, 4=Cooling and Heating)            |
| `minSetpointDeadBand` ⁴            | number  | 0-127        | Min temp difference between heat/cool, setpoints **and limits** (tenths of °C) |
| `minHeatSetpointLimit`             | number  | 700-3000     | Minimum heating setpoint                                           |
| `maxHeatSetpointLimit`             | number  | 700-3000     | Maximum heating setpoint                                           |
| `minCoolSetpointLimit`             | number  | 1600-3200    | Minimum cooling setpoint                                           |
| `maxCoolSetpointLimit`             | number  | 1600-3200    | Maximum cooling setpoint                                           |

¹ `localTemperature` is **read-only** and automatically populated from `externalMeasuredIndoorTemperature` or a TemperatureMeasurement cluster
² Temperature values are in **hundredths of degrees Celsius**: `2500` = `25.00°C`
³ Requires **Occupancy feature** enabled (see Features section below)
⁴ Required for **Auto mode** - value is in **tenths of degrees**: `20` = `2.0°C`. Note that the setpoints above are in **hundredths**, so this value is multiplied by 10 before being compared with them

#### Features

The Thermostat device type supports several optional features, and Homebridge
works out which ones your accessory needs **from the setpoints you declare**.
There is nothing extra to configure:

| You declare | Features enabled |
|---|---|
| `occupiedHeatingSetpoint` (or `unoccupiedHeatingSetpoint`) | **Heating** |
| `occupiedCoolingSetpoint` (or `unoccupiedCoolingSetpoint`) | **Cooling** |
| both a heating and a cooling setpoint | **Heating, Cooling, AutoMode** |
| either `unoccupied*` setpoint | adds **Occupancy** |
| no setpoints at all | **Heating** (the spec requires at least one) |

This matters for accessories that only do one thing. A heating-only thermostat
should declare a heating setpoint and no cooling setpoint - it then advertises
`Heating` alone, and the Home app offers only Heat and Off. Declaring a cooling
setpoint "just in case" makes it claim a capability it does not have.

> [!NOTE]
> Requires Homebridge v2.3.0 or later. Before that the device type was fixed to
> Heating, Cooling, AutoMode and Occupancy regardless of what the accessory
> declared, so a heating-only thermostat could not be represented without
> rewriting the cluster by hand.

**Room air conditioners** (`api.matter?.deviceTypes.RoomAirConditioner`) work
differently. Every air conditioner declares both setpoints, so they are not
taken as a request for Auto: the stock type has **Heating** and **Cooling**
only. From Homebridge v2.5.0, Homebridge adds **AutoMode** when the accessory
asks for it explicitly - it starts in Auto (`systemMode: 1`) or declares
`minSetpointDeadBand`. Auto brings the deadband rules below with it, so check
the setpoint limits. Before v2.5.0, an air conditioner that started in Auto
failed to register. If you compose the cluster yourself with
`deviceRequirements.RoomAirConditioner`, your choice is used as given.

#### Customising Features

> [!NOTE]
> Requires **Homebridge v2.4.0** or later. See [Customising Features](https://github.com/homebridge-plugins/homebridge-matter/wiki/Customising-Features)
> for the full guide covering every device type.

If you need a combination the detection cannot infer, compose the cluster
yourself using `api.matter.deviceRequirements` — Homebridge then uses your
feature choices as given instead of detecting its own.

The classic case is a thermostat that heats and cools but has **no Auto mode**
(the user picks Heat or Cool; there is no auto-changeover). Declaring both
setpoints would normally enable AutoMode too, so this needs composing:

```typescript
const matter = api.matter!

// Heating and Cooling, no AutoMode
const deviceType = matter.deviceTypes.Thermostat.with(
  matter.deviceRequirements.Thermostat.ThermostatServer.with('Heating', 'Cooling'),
)
```

Then declare the cluster state to match:

```typescript
clusters: {
  thermostat: {
    externalMeasuredIndoorTemperature: 2100,  // 21.00°C
    occupiedHeatingSetpoint: 2000,            // 20.00°C
    occupiedCoolingSetpoint: 2400,            // 24.00°C
    minHeatSetpointLimit: 700,                // 7.00°C
    maxHeatSetpointLimit: 3000,               // 30.00°C
    minCoolSetpointLimit: 1600,               // 16.00°C
    maxCoolSetpointLimit: 3200,               // 32.00°C
    controlSequenceOfOperation: 4,            // cooling and heating
    systemMode: 4,                            // heat — Auto (1) is not valid without AutoMode
  },
}
```

Three consequences of AutoMode being gone, all of which make life simpler:

- `systemMode` must not be `Auto` (1) — start it on Heat (4) or Cool (3). The
  Home app then offers Off / Heat / Cool with no Auto option.
- **No `minSetpointDeadBand`** — the deadband is an Auto-mode concept and must
  not be declared without it.
- **The deadband rules on the setpoint limits below no longer apply**, so the
  full spec range is fine on both sides.

> [!IMPORTANT]
> Once you compose the cluster yourself, you own **all** of its feature
> choices. If you also declare `unoccupied*` setpoints, include `'Occupancy'`
> in the `.with()` call — Homebridge no longer adds it for you.

**Auto Mode Requirements**:

- Set `minSetpointDeadBand` — the smallest gap allowed between heating and
  cooling. It is in **tenths** of a degree, so `20` means 2.0°C.
- ⚠️ **The deadband applies to the limits, not only to the setpoints.** Both of
  these must hold, in hundredths of a degree:
  - `maxCoolSetpointLimit - maxHeatSetpointLimit >= minSetpointDeadBand × 10`
  - `minCoolSetpointLimit - minHeatSetpointLimit >= minSetpointDeadBand × 10`
- ⚠️ **The spec's absolute maxima are 30.00°C heating and 32.00°C cooling — a
  gap of exactly 2.0°C.** So a thermostat using the full range cannot have a
  deadband above `20`. To use `25` you would have to lower
  `maxHeatSetpointLimit` to `2950` to make room for it.
- Getting this wrong is not rejected when the accessory is created. Homebridge
  v2.3.0 and later warns at startup with the offending numbers, so check the log
  from when the accessory was set up.
  - On Homebridge v2.6.0, the limits are then moved so they fit, so they may not
    be the ones you set.
  - On older versions, **every** setpoint change can fail with
    `Thermostat setpoints could not be reconciled within the configured limits`,
    while changing the system mode still works.
- Example: heat at 20°C, cool at 24°C — a 4°C gap, comfortably above the minimum

**Occupancy Feature**:
- Enables energy-saving modes when home is unoccupied
- Requires `externallyMeasuredOccupancy: boolean` to be set (use this for external sensors)
- Automatically uses unoccupied setpoints when `externallyMeasuredOccupancy = false`

**System Mode Values**:

| Value | Mode              | Description                                    |
|-------|-------------------|------------------------------------------------|
| 0     | Off               | System is off                                  |
| 1     | Auto              | Automatic heating/cooling based on temperature |
| 2     | Reserved          | Reserved (not used)                            |
| 3     | Cool              | Cooling mode                                   |
| 4     | Heat              | Heating mode                                   |
| 5     | Emergency Heating | Emergency heat mode                            |
| 6     | Precooling        | Precooling mode                                |
| 7     | Fan Only          | Fan only (no heating/cooling)                  |
| 8     | Dry               | Dehumidifying                                  |
| 9     | Sleep             | Sleep mode                                     |

**Control Sequence of Operation Values**:

| Value | Description                     |
|-------|---------------------------------|
| 0     | Cooling only                    |
| 1     | Cooling with reheat             |
| 2     | Heating only                    |
| 3     | Heating with reheat             |
| 4     | Cooling and heating             |
| 5     | Cooling and heating with reheat |

#### Reading State

```typescript
// Read current temperature
const tempHundredths = (await api.matter!.getAccessoryState(accessory.UUID, 'thermostat'))?.localTemperature
const celsius = tempHundredths / 100
log.info(`Current temperature: ${celsius}°C`)

// Read heating setpoint
const heatSetpoint = ((await api.matter!.getAccessoryState(accessory.UUID, 'thermostat'))?.occupiedHeatingSetpoint ?? 0) / 100
log.info(`Heating setpoint: ${heatSetpoint}°C`)

// Read cooling setpoint (if supported)
const coolSetpoint = ((await api.matter!.getAccessoryState(accessory.UUID, 'thermostat'))?.occupiedCoolingSetpoint ?? 0) / 100
log.info(`Cooling setpoint: ${coolSetpoint}°C`)

// Read system mode
const mode = (await api.matter!.getAccessoryState(accessory.UUID, 'thermostat'))?.systemMode
const modeNames = ['Off', 'Auto', 'Reserved', 'Cool', 'Heat', 'Emergency Heating', 'Precooling', 'Fan Only']
log.info(`System mode: ${modeNames[mode]}`)
```

**Initial State** (with Auto Mode and Occupancy):

```typescript
clusters: {
  thermostat: {
    externalMeasuredIndoorTemperature: 2100,  // 21.00°C - use this instead of localTemperature
    occupiedHeatingSetpoint: 2000,            // 20.00°C - heating target when occupied
    occupiedCoolingSetpoint: 2400,            // 24.00°C - cooling target when occupied
    unoccupiedHeatingSetpoint: 1800,          // 18.00°C - heating target when away
    unoccupiedCoolingSetpoint: 2600,          // 26.00°C - cooling target when away
    minHeatSetpointLimit: 700,                // 7.00°C
    maxHeatSetpointLimit: 3000,               // 30.00°C
    minCoolSetpointLimit: 1600,               // 16.00°C
    maxCoolSetpointLimit: 3200,               // 32.00°C
    minSetpointDeadBand: 20,                  // 2.0°C minimum difference (required for Auto mode)
                                              // 20 is the largest value the limits above allow:
                                              // maxCool 3200 - maxHeat 3000 = 200, and 20 x 10 = 200
    controlSequenceOfOperation: 4,            // Cooling and Heating
    systemMode: 1,                            // Auto mode
    externallyMeasuredOccupancy: true,        // Currently occupied (via external sensor)
  },
}
```

**Minimal State** (Heating Only):

```typescript
clusters: {
  thermostat: {
    externalMeasuredIndoorTemperature: 2100,
    occupiedHeatingSetpoint: 2000,
    minHeatSetpointLimit: 700,
    maxHeatSetpointLimit: 3000,
    controlSequenceOfOperation: 2,  // Heating only
    systemMode: 4,                  // Heat
  },
}
```

Because there is no cooling setpoint here, this accessory advertises the
**Heating** feature only, and the Home app offers just Heat and Off. This is the
right shape for a boiler, a spa heater or an electric radiator.

<details>
<summary><h4>Handlers</h4></summary>

```typescript
import type { MatterRequests } from 'homebridge'

handlers: {
  thermostat: {
    /**
     * Called when user changes system mode in Home app
     */
    systemModeChange: async (request: { systemMode: number, oldSystemMode: number }) => {
      const { systemMode, oldSystemMode } = request

      // Matter Thermostat SystemMode enum: 0=Off, 1=Auto, 3=Cool, 4=Heat, 5=EmergencyHeat, 6=Precooling, 7=FanOnly
      const modeNames = ['Off', 'Auto', 'Reserved', 'Cool', 'Heat', 'Emergency Heating', 'Precooling', 'Fan Only']
      const modeName = modeNames[systemMode] || `Unknown (${systemMode})`

      log.info(`System mode changed to: ${modeName}`)
      await myThermostatAPI.setSystemMode(systemMode)
      // State automatically updated by Homebridge
    },

    /**
     * Called when user adjusts heating setpoint in Home app (when occupied)
     */
    occupiedHeatingSetpointChange: async (request: { occupiedHeatingSetpoint: number, oldOccupiedHeatingSetpoint: number }) => {
      const celsius = request.occupiedHeatingSetpoint / 100

      log.info(`Heating setpoint changed to: ${celsius}°C`)
      await myThermostatAPI.setHeatingSetpoint(celsius)
      // State automatically updated by Homebridge
    },

    /**
     * Called when user adjusts cooling setpoint in Home app (when occupied)
     */
    occupiedCoolingSetpointChange: async (request: { occupiedCoolingSetpoint: number, oldOccupiedCoolingSetpoint: number }) => {
      const celsius = request.occupiedCoolingSetpoint / 100

      log.info(`Cooling setpoint changed to: ${celsius}°C`)
      await myThermostatAPI.setCoolingSetpoint(celsius)
      // State automatically updated by Homebridge
    },

    /**
     * Called when a controller changes the heating setpoint used while nobody is there
     * (Occupancy feature only). From Homebridge v2.5.1.
     */
    unoccupiedHeatingSetpointChange: async (request: { unoccupiedHeatingSetpoint: number, oldUnoccupiedHeatingSetpoint: number }) => {
      const celsius = request.unoccupiedHeatingSetpoint / 100

      log.info(`Unoccupied heating setpoint changed to: ${celsius}°C`)
      await myThermostatAPI.setAwayHeatingSetpoint(celsius)
      // State automatically updated by Homebridge
    },

    /**
     * Called when a controller changes the cooling setpoint used while nobody is there
     * (Occupancy feature only). From Homebridge v2.5.1.
     */
    unoccupiedCoolingSetpointChange: async (request: { unoccupiedCoolingSetpoint: number, oldUnoccupiedCoolingSetpoint: number }) => {
      const celsius = request.unoccupiedCoolingSetpoint / 100

      log.info(`Unoccupied cooling setpoint changed to: ${celsius}°C`)
      await myThermostatAPI.setAwayCoolingSetpoint(celsius)
      // State automatically updated by Homebridge
    },

    /**
     * Called when user raises or lowers setpoint using +/- buttons
     */
    setpointRaiseLower: async (request: MatterRequests.SetpointRaiseLower) => {
      const { mode, amount } = request
      const tempChange = amount / 10  // convert from tenths to degrees

      log.info(`Adjusting setpoint by ${tempChange}°C (mode: ${mode})`)
      // mode: 0=Heat, 1=Cool, 2=Both
      await myThermostatAPI.adjustSetpoint(mode, tempChange)
      // State automatically updated by Homebridge
    },
  },
}
```

</details>

#### Updating State

```typescript
// Update current temperature (use externalMeasuredIndoorTemperature, not localTemperature)
async function updateTemperature(celsius: number) {
  const value = Math.round(celsius * 100)

  await api.matter?.updateAccessoryState(
    uuid,
    api.matter?.clusterNames.Thermostat,
    { externalMeasuredIndoorTemperature: value }  // This auto-populates localTemperature
  )

  log.info(`Temperature: ${celsius}°C`)
}

// Update heating setpoint
async function updateHeatingSetpoint(celsius: number) {
  const value = Math.round(celsius * 100)

  await api.matter?.updateAccessoryState(
    uuid,
    api.matter?.clusterNames.Thermostat,
    { occupiedHeatingSetpoint: value }
  )

  log.info(`Heating setpoint: ${celsius}°C`)
}

// Update cooling setpoint
async function updateCoolingSetpoint(celsius: number) {
  const value = Math.round(celsius * 100)

  await api.matter?.updateAccessoryState(
    uuid,
    api.matter?.clusterNames.Thermostat,
    { occupiedCoolingSetpoint: value }
  )

  log.info(`Cooling setpoint: ${celsius}°C`)
}

// Update system mode
async function updateSystemMode(mode: number) {
  await api.matter?.updateAccessoryState(
    uuid,
    api.matter?.clusterNames.Thermostat,
    { systemMode: mode }
  )

  const modeNames = ['Off', 'Auto', 'Reserved', 'Cool', 'Heat', 'Emergency Heating', 'Precooling', 'Fan Only']
  log.info(`System mode: ${modeNames[mode]}`)
}

// Update occupancy state
async function updateOccupancy(occupied: boolean) {
  await api.matter?.updateAccessoryState(
    uuid,
    api.matter?.clusterNames.Thermostat,
    { externallyMeasuredOccupancy: occupied }
  )

  log.info(`Occupancy: ${occupied ? 'occupied' : 'unoccupied'}`)
}

// Update unoccupied setpoints (for energy saving when away)
async function updateUnoccupiedSetpoints(heating: number, cooling: number) {
  await api.matter?.updateAccessoryState(
    uuid,
    api.matter?.clusterNames.Thermostat,
    {
      unoccupiedHeatingSetpoint: Math.round(heating * 100),
      unoccupiedCoolingSetpoint: Math.round(cooling * 100),
    }
  )

  log.info(`Unoccupied setpoints - Heat: ${heating}°C, Cool: ${cooling}°C`)
}
```

> **Note**: `localTemperature` is read-only. Always use `externalMeasuredIndoorTemperature` to update the current temperature reading.

---

## Fan

| Property                 | Value                                                                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| **Device Type**          | `api.matter?.deviceTypes.Fan`                                                                                                                  |
| **Description**          | A fan with variable speed control and multiple fan modes.                                                                                     |
| **Matter Specification** | § 9.2                                                                                                                                         |

#### `FanControl` Cluster

Controls fan mode and speed.

#### Attributes

| Attribute          | Type   | Range/Values | Description                                                   |
|--------------------|--------|--------------|---------------------------------------------------------------|
| `fanMode`          | number | 0-6          | Current fan mode (0=Off, 1=Low, 2=Medium, 3=High, 4=On, etc.) |
| `fanModeSequence`  | number | 0-5          | Supported fan mode sequence                                   |
| `percentSetting`   | number | 0-100        | Target fan speed percentage (0=off, 1-100=on with speed)      |
| `percentCurrent`   | number | 0-100        | Current fan speed percentage                                  |

**Fan Mode Values**:

| Value | Mode   | Description        |
|-------|--------|--------------------|
| 0     | Off    | Fan is off         |
| 1     | Low    | Low speed          |
| 2     | Medium | Medium speed       |
| 3     | High   | High speed         |
| 4     | On     | On (no speed info) |
| 5     | Auto   | Automatic mode     |
| 6     | Smart  | Smart mode         |

**Fan Mode Sequence Values**:

| Value | Description           | Available Modes           |
|-------|-----------------------|---------------------------|
| 0     | Off/Low/Med/High      | Off, Low, Med, High       |
| 1     | Off/Low/High          | Off, Low, High            |
| 2     | Off/Low/Med/High/Auto | Off, Low, Med, High, Auto |
| 3     | Off/Low/High/Auto     | Off, Low, High, Auto      |
| 4     | Off/High/Auto         | Off, High, Auto           |
| 5     | Off/High              | Off, High                 |

**Auto mode**: Auto is an optional feature of the FanControl cluster, and the plain `Fan` device type does not include it. From Homebridge v2.5.0, a fan that declares a `fanModeSequence` offering Auto (2, 3 or 4) gets the Auto feature turned on at registration, keeping any other features already chosen. Before v2.5.0, such a fan failed to register.

#### Reading State

```typescript
const mode = (await api.matter!.getAccessoryState(accessory.UUID, 'fanControl'))?.fanMode
const speed = (await api.matter!.getAccessoryState(accessory.UUID, 'fanControl'))?.percentSetting

const modeNames = ['Off', 'Low', 'Medium', 'High', 'On', 'Auto', 'Smart']
log.info(`Fan mode: ${modeNames[mode]}, Speed: ${speed}%`)
```

**Detecting On/Off vs Speed Changes**:

The `percentSetting` attribute is used for both on/off control and speed adjustment. To distinguish between the two:

```typescript
// In percentSettingChange handler — types are automatically inferred
fanControl: {
  percentSettingChange: async (request) => {
    const percent = request.percentSetting ?? 0
    const isOff = percent === 0
    const wasOff = (request.oldPercentSetting ?? 0) === 0

    // Check if on/off state changed
    if (isOff !== wasOff) {
      log.info(`Fan turned ${isOff ? 'off' : 'on'}`)
      await myFanAPI.setPower(!isOff)
    }

    // Update speed (only if not turning off)
    if (!isOff) {
      log.info(`Fan speed changed to: ${percent}%`)
      await myFanAPI.setSpeed(percent)
    }
  },
}
```

<details>
<summary><h4>Handlers</h4></summary>

```typescript
handlers: {
  fanControl: {
    /**
     * Called when user changes fan mode via Home app
     * Handler types are automatically inferred from ClusterHandlerMap
     */
    fanModeChange: async (request) => {
      const modeNames = ['Off', 'Low', 'Medium', 'High', 'On', 'Auto', 'Smart']
      const modeName = modeNames[request.fanMode] || `Unknown (${request.fanMode})`

      log.info(`Fan mode changed to: ${modeName}`)
      await myFanAPI.setMode(request.fanMode)
      // State automatically updated by Homebridge
    },

    /**
     * Called when user adjusts fan speed via Home app
     * Also handles on/off transitions
     */
    percentSettingChange: async (request) => {
      const percent = request.percentSetting ?? 0
      const isOff = percent === 0
      const wasOff = (request.oldPercentSetting ?? 0) === 0

      // Detect on/off state change
      if (isOff !== wasOff) {
        log.info(`Fan turned ${isOff ? 'off' : 'on'}`)
        await myFanAPI.setPower(!isOff)
      }

      // Update speed (only when not off)
      if (!isOff) {
        log.info(`Fan speed changed to: ${percent}%`)
        await myFanAPI.setSpeed(percent)
      }
      // State automatically updated by Homebridge
    },
  },
}
```

</details>

#### Updating State

```typescript
// Update fan mode
async function updateFanMode(mode: number) {
  await api.matter?.updateAccessoryState(
    uuid,
    api.matter?.clusterNames.FanControl,
    { fanMode: mode }
  )

  const modeNames = ['Off', 'Low', 'Medium', 'High', 'On', 'Auto', 'Smart']
  log.info(`Fan mode: ${modeNames[mode]}`)
}

// Update fan speed
async function updateFanSpeed(percent: number) {
  await api.matter?.updateAccessoryState(
    uuid,
    api.matter?.clusterNames.FanControl,
    {
      percentSetting: percent,
      percentCurrent: percent,
    }
  )

  log.info(`Fan speed: ${percent}%`)
}
```
