## HVAC Devices

This guide covers Matter device types for HVAC (Heating, Ventilation, and Air Conditioning) devices, including thermostats and fans.

---

## Thermostat

| Property                 | Value                                                                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| **Device Type**          | `api.matter.deviceTypes.Thermostat`                                                                                                           |
| **Description**          | A thermostat with heating and/or cooling control, temperature setpoints, and system mode management.                                          |
| **Matter Specification** | § 9.1                                                                                                                                         |

#### `Thermostat` Cluster

Controls HVAC system mode and setpoints, and reports the current temperature.

#### Attributes

| Attribute                    | Type   | Range/Values | Description                                               |
|------------------------------|--------|--------------|-----------------------------------------------------------|
| `localTemperature`           | number | -27315-32767 | Current temperature (hundredths of °C) ¹                  |
| `occupiedHeatingSetpoint`    | number | 700-3000     | Target heating temperature (hundredths of °C)             |
| `occupiedCoolingSetpoint`    | number | 1600-3200    | Target cooling temperature (hundredths of °C)             |
| `systemMode`                 | number | 0-7          | Current system mode (0=Off, 1=Auto, 3=Cool, 4=Heat, etc.) |
| `controlSequenceOfOperation` | number | 0-5          | Supported modes (2=Heating only, 4=Cooling and Heating)   |
| `minHeatSetpointLimit`       | number | 700-3000     | Minimum heating setpoint                                  |
| `maxHeatSetpointLimit`       | number | 700-3000     | Maximum heating setpoint                                  |
| `minCoolSetpointLimit`       | number | 1600-3200    | Minimum cooling setpoint                                  |
| `maxCoolSetpointLimit`       | number | 1600-3200    | Maximum cooling setpoint                                  |

¹ Temperature values are in **hundredths of degrees Celsius**: `2500` = `25.00°C`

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
const tempHundredths = accessory.clusters.thermostat.localTemperature
const celsius = tempHundredths / 100
log.info(`Current temperature: ${celsius}°C`)

// Read heating setpoint
const heatSetpoint = accessory.clusters.thermostat.occupiedHeatingSetpoint / 100
log.info(`Heating setpoint: ${heatSetpoint}°C`)

// Read cooling setpoint (if supported)
const coolSetpoint = accessory.clusters.thermostat.occupiedCoolingSetpoint / 100
log.info(`Cooling setpoint: ${coolSetpoint}°C`)

// Read system mode
const mode = accessory.clusters.thermostat.systemMode
const modeNames = ['Off', 'Auto', 'Reserved', 'Cool', 'Heat', 'Emergency Heating', 'Precooling', 'Fan Only']
log.info(`System mode: ${modeNames[mode]}`)
```

**Initial State** (Heating and Cooling):

```typescript
clusters: {
  thermostat: {
    localTemperature: 2100,              // 21.00°C
    occupiedHeatingSetpoint: 2000,       // 20.00°C
    occupiedCoolingSetpoint: 2400,       // 24.00°C
    minHeatSetpointLimit: 700,           // 7.00°C
    maxHeatSetpointLimit: 3000,          // 30.00°C
    minCoolSetpointLimit: 1600,          // 16.00°C
    maxCoolSetpointLimit: 3200,          // 32.00°C
    controlSequenceOfOperation: 4,       // Cooling and Heating
    systemMode: 0,                       // Off
  },
}
```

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
     * Called when user adjusts heating setpoint in Home app
     */
    heatingSetpointChange: async (request: { heatingSetpoint: number, oldHeatingSetpoint: number }) => {
      const celsius = request.heatingSetpoint / 100

      log.info(`Heating setpoint changed to: ${celsius}°C`)
      await myThermostatAPI.setHeatingSetpoint(celsius)
      // State automatically updated by Homebridge
    },

    /**
     * Called when user adjusts cooling setpoint in Home app
     */
    coolingSetpointChange: async (request: { coolingSetpoint: number, oldCoolingSetpoint: number }) => {
      const celsius = request.coolingSetpoint / 100

      log.info(`Cooling setpoint changed to: ${celsius}°C`)
      await myThermostatAPI.setCoolingSetpoint(celsius)
      // State automatically updated by Homebridge
    },
  },
}
```

</details>

#### Updating State

```typescript
// Update current temperature
async function updateTemperature(celsius: number) {
  const value = Math.round(celsius * 100)

  await api.matter.updateAccessoryState(
    uuid,
    api.matter.clusterNames.Thermostat,
    { localTemperature: value }
  )

  log.info(`Temperature: ${celsius}°C`)
}

// Update heating setpoint
async function updateHeatingSetpoint(celsius: number) {
  const value = Math.round(celsius * 100)

  await api.matter.updateAccessoryState(
    uuid,
    api.matter.clusterNames.Thermostat,
    { occupiedHeatingSetpoint: value }
  )

  log.info(`Heating setpoint: ${celsius}°C`)
}

// Update cooling setpoint
async function updateCoolingSetpoint(celsius: number) {
  const value = Math.round(celsius * 100)

  await api.matter.updateAccessoryState(
    uuid,
    api.matter.clusterNames.Thermostat,
    { occupiedCoolingSetpoint: value }
  )

  log.info(`Cooling setpoint: ${celsius}°C`)
}

// Update system mode
async function updateSystemMode(mode: number) {
  await api.matter.updateAccessoryState(
    uuid,
    api.matter.clusterNames.Thermostat,
    { systemMode: mode }
  )

  const modeNames = ['Off', 'Auto', 'Reserved', 'Cool', 'Heat', 'Emergency Heating', 'Precooling', 'Fan Only']
  log.info(`System mode: ${modeNames[mode]}`)
}
```

---

## Fan

| Property                 | Value                                                                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| **Device Type**          | `api.matter.deviceTypes.Fan`                                                                                                                  |
| **Description**          | A fan with variable speed control and multiple fan modes.                                                                                     |
| **Matter Specification** | § 9.2                                                                                                                                         |

#### `FanControl` Cluster

Controls fan mode and speed.

#### Attributes

| Attribute          | Type   | Range/Values | Description                                                   |
|--------------------|--------|--------------|---------------------------------------------------------------|
| `fanMode`          | number | 0-6          | Current fan mode (0=Off, 1=Low, 2=Medium, 3=High, 4=On, etc.) |
| `fanModeSequence`  | number | 0-4          | Supported fan mode sequence                                   |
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
| 4     | Off/On/Auto           | Off, On, Auto             |

#### Reading State

```typescript
const mode = accessory.clusters.fanControl.fanMode
const speed = accessory.clusters.fanControl.percentSetting

const modeNames = ['Off', 'Low', 'Medium', 'High', 'On', 'Auto', 'Smart']
log.info(`Fan mode: ${modeNames[mode]}, Speed: ${speed}%`)
```

**Detecting On/Off vs Speed Changes**:

The `percentSetting` attribute is used for both on/off control and speed adjustment. To distinguish between the two:

```typescript
// In percentSettingChange handler
fanControl: {
  percentSettingChange: async (request: { percentSetting: number | null, oldPercentSetting: number | null }) => {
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
import type { MatterRequests } from 'homebridge'

handlers: {
  fanControl: {
    /**
     * Called when user uses step control (increase/decrease button)
     */
    step: async (request: MatterRequests.FanStep) => {
      const { direction, wrap, lowestOff } = request
      const dirStr = direction === 0 ? 'increase' : 'decrease'

      log.info(`Fan step ${dirStr} (wrap: ${wrap}, lowestOff: ${lowestOff})`)
      await myFanAPI.step(direction, wrap, lowestOff)
      // State automatically updated by Homebridge
    },

    /**
     * Called when user changes fan mode via Home app
     */
    fanModeChange: async (request: { fanMode: number, oldFanMode: number }) => {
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
    percentSettingChange: async (request: { percentSetting: number | null, oldPercentSetting: number | null }) => {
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
  await api.matter.updateAccessoryState(
    uuid,
    api.matter.clusterNames.FanControl,
    { fanMode: mode }
  )

  const modeNames = ['Off', 'Low', 'Medium', 'High', 'On', 'Auto', 'Smart']
  log.info(`Fan mode: ${modeNames[mode]}`)
}

// Update fan speed
async function updateFanSpeed(percent: number) {
  await api.matter.updateAccessoryState(
    uuid,
    api.matter.clusterNames.FanControl,
    {
      percentSetting: percent,
      percentCurrent: percent,
    }
  )

  log.info(`Fan speed: ${percent}%`)
}
```
