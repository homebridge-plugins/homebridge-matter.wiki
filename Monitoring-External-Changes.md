## Monitoring External Changes

To implement Flow B (physical device → Home app), you must monitor your physical device and call `updateAccessoryState()` when it changes externally.

There are two approaches.

> [!TIP]
> Inside a `BaseMatterAccessory` subclass, the snippets below are even cleaner — replace `await api.matter?.updateAccessoryState(uuid, api.matter?.clusterNames.OnOff, { onOff })` with `await this.updateState(this.matter.clusterNames.OnOff, { onOff })`. See [State Management → Typed Helpers](State-Management#typed-helpers-in-basematteraccessory).

### Recommended: Event-Based Updates

Use this when your device supports push notifications (MQTT, WebSocket, webhooks, SSE).

**Advantages**:
- ✅ Instant updates
- ✅ More efficient
- ✅ Better user experience
- ✅ Lower overhead

#### MQTT Example

```typescript
import mqtt from 'mqtt'

const mqttClient = mqtt.connect('mqtt://broker-url')

mqttClient.subscribe('home/light-001/status')
mqttClient.on('message', async (topic, message) => {
  if (topic === 'home/light-001/status') {
    const deviceState = JSON.parse(message.toString())
    const deviceIsOn = deviceState.state === 'ON'

    // Compare with current Matter state
    const currentMatterState = (await api.matter?.getAccessoryState(accessory.UUID, 'onOff'))?.onOff

    if (deviceIsOn !== currentMatterState) {
      log.info(`Device changed: ${deviceIsOn ? 'ON' : 'OFF'}`)

      // Update Matter state
      await api.matter?.updateAccessoryState(
        accessory.UUID,
        api.matter?.clusterNames.OnOff,
        { onOff: deviceIsOn }
      )
    }
  }
})
```

#### WebSocket Example

```typescript
import WebSocket from 'ws'

const ws = new WebSocket('wss://api.example.com/devices/light-001/events')

ws.on('message', async (data) => {
  const event = JSON.parse(data.toString())

  if (event.type === 'state_changed') {
    const deviceIsOn = event.state === 'ON'
    const currentMatterState = (await api.matter?.getAccessoryState(accessory.UUID, 'onOff'))?.onOff

    if (deviceIsOn !== currentMatterState) {
      await api.matter?.updateAccessoryState(
        accessory.UUID,
        api.matter?.clusterNames.OnOff,
        { onOff: deviceIsOn }
      )
    }
  }
})

// Handle reconnection
ws.on('close', () => {
  log.warn('WebSocket disconnected, reconnecting in 5s...')
  setTimeout(() => startWebSocket(), 5000)
})
```

#### Webhook Example

```typescript
import express from 'express'

const app = express()
app.use(express.json())

app.post('/webhook/light-001/state', async (req, res) => {
  const deviceIsOn = req.body.state === 'ON'
  const currentMatterState = (await api.matter?.getAccessoryState(accessory.UUID, 'onOff'))?.onOff

  if (deviceIsOn !== currentMatterState) {
    await api.matter?.updateAccessoryState(
      accessory.UUID,
      api.matter?.clusterNames.OnOff,
      { onOff: deviceIsOn }
    )
  }

  res.sendStatus(200)
})

app.listen(3000)
```

### Fallback: Polling-Based Updates

Use this **only** if your device doesn't support events.

**Disadvantages**:
- ⚠️ Delayed updates (depends on interval)
- ⚠️ Higher network overhead
- ⚠️ Can strain device APIs
- ⚠️ Use 5-10 second intervals minimum

```typescript
setInterval(async () => {
  try {
    // Fetch state from physical device
    const response = await fetch('https://api.example.com/devices/light-001/state')
    const data = await response.json()
    const deviceIsOn = data.state === 'ON'

    // Compare with current Matter state
    const currentMatterState = (await api.matter?.getAccessoryState(accessory.UUID, 'onOff'))?.onOff

    // Only update if changed (avoid unnecessary updates)
    if (deviceIsOn !== currentMatterState) {
      log.info(`Device changed (polling): ${deviceIsOn ? 'ON' : 'OFF'}`)

      await api.matter?.updateAccessoryState(
        accessory.UUID,
        api.matter?.clusterNames.OnOff,
        { onOff: deviceIsOn }
      )
    }
  } catch (error) {
    log.error(`Error polling device: ${error}`)
  }
}, 5000) // Poll every 5 seconds
```

### Best Practices

#### Always Compare Before Updating

Check if the state actually changed before calling `updateAccessoryState()`:

```typescript
// ✅ GOOD: Only update if changed
const currentState = (await api.matter?.getAccessoryState(accessory.UUID, 'onOff'))?.onOff
if (newState !== currentState) {
  await api.matter?.updateAccessoryState(uuid, api.matter?.clusterNames.OnOff, { onOff: newState })
}

// ❌ BAD: Updates even if unchanged
await api.matter?.updateAccessoryState(uuid, api.matter?.clusterNames.OnOff, { onOff: newState })
```

#### Use Events Over Polling

Prefer event-based updates whenever possible:

```typescript
// ✅ GOOD: Event-based (instant, efficient)
mqttClient.on('message', updateMatterState)

// ⚠️ OK: Polling as fallback (delayed, overhead)
setInterval(pollAndUpdate, 5000)
```

#### Handle Connection Failures

Implement retry logic for event sources:

```typescript
function connectMQTT() {
  const client = mqtt.connect('mqtt://broker')

  client.on('error', (error) => {
    log.error('MQTT error:', error)
  })

  client.on('close', () => {
    log.warn('MQTT disconnected, reconnecting in 5s...')
    setTimeout(connectMQTT, 5000)
  })

  return client
}
```
