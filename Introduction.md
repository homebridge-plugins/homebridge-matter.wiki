## What is This Guide?

The Homebridge Matter API allows you to create **virtual Matter devices** that bridge your physical IoT devices (cloud API, HTTP, MQTT, etc.) to the Matter protocol, making them accessible in Apple Home and other Matter-compatible platforms.

## Quick Navigation

### For Beginners
- **[Core Concepts](Core-Concepts)** - Understand Matter architecture and how it compares to HAP
- **[Getting Started](Getting-Started)** - Your first Matter device implementation
- **[State Management](State-Management)** - Reading and updating device state

### For Developers
- **[Monitoring External Changes](Monitoring-External-Changes)** - Keep Matter devices in sync with physical devices
- **[Best Practices](Best-Practices)** - Recommended patterns and common pitfalls
- **[Advanced Patterns](Advanced-Patterns)** - Multi-component devices and custom implementations

### Reference
- **[API Reference](API-Reference)** - Complete API documentation
- **[Matter Types](Matter-Types)** - Type definitions and constants
- **[Value Conversions](Value-Conversions)** - Converting between Matter values and standard units

### Device Implementations
Detailed examples for every supported device type:
- **[Lighting Devices](Devices-Lighting)** - On/Off, Dimmable, Color Temperature, and Color Lights
- **[Switches & Outlets](Devices-Switches-Outlets)** - Smart switches and power outlets
- **[Sensors](Devices-Sensors)** - Contact, Motion, Temperature, Humidity, Smoke, and Leak sensors
- **[HVAC Devices](Devices-HVAC)** - Thermostats and fans
- **[Security Devices](Devices-Security)** - Door locks
- **[Window Coverings](Devices-Window-Coverings)** - Blinds, shades, and curtains
- **[Appliances](Devices-Appliances)** - Robotic vacuum cleaners

## Key Concepts

### Virtual vs Physical Devices

Matter devices in Homebridge are **virtual devices** that bridge your physical IoT devices:

- **Physical Device**: Your actual IoT device (controlled via API, MQTT, HTTP, etc.)
- **Virtual Matter Device**: A Matter representation in Homebridge that the Home app communicates with
- **Your Plugin**: Acts as the bridge between the two, translating commands and synchronising state

### The Two-Way Flow

Every Matter device has **two separate flows**:

1. **Home App → Physical Device** (automatic) - When users control via the Home app, your handlers run, and Homebridge automatically updates Matter state
2. **Physical Device → Home App** (manual) - When your physical device changes externally, you must detect the change and call `updateAccessoryState()`

See [Getting Started](Getting-Started#the-two-way-flow-architecture) for details.

### Coming from HAP?

If you're familiar with HomeKit Accessory Protocol (HAP):

| HAP Concept | Matter Equivalent | Description |
|-------------|-------------------|-------------|
| **Accessory** | **Endpoint** | The device (one tile in Home app) |
| **Service** | **Cluster** | A capability (Lightbulb, Switch, etc.) |
| **Characteristic** | **Attribute** | A property (On, Brightness, Temperature, etc.) |

The main difference: Matter uses a **declarative configuration** approach (define everything upfront) instead of HAP's object-oriented approach (add services, set characteristics).

## Getting Help

- Found a bug? [Report an issue](https://github.com/homebridge-plugins/homebridge-matter/issues)
- Need help? Check the [Best Practices](Best-Practices) guide
- Want to implement a specific device? See the [Device Reference](Devices-Lighting)

## Additional Resources

- [Matter Specification](https://csa-iot.org/all-solutions/matter/)
- [Homebridge Documentation](https://developers.homebridge.io/)
- [Homebridge Plugin Development](https://developers.homebridge.io/#/api/platform-plugins)
