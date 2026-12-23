## What is This Guide?

The Homebridge Matter API allows you to create **virtual Matter devices** that bridge your physical IoT devices (cloud API, HTTP, MQTT, etc.) to the Matter protocol, making them accessible in Apple Home and other Matter-compatible platforms.

## Quick Navigation

### Getting Started
- **[Enabling Matter](Enabling-Matter)** - Set up Matter in the Homebridge UI
- **[Configuration](Configuration)** - The example plugin's options

### Development Guide
- **[Core Concepts](Core-Concepts)** - Understand Matter architecture and how it compares to HAP
- **[Getting Started](Getting-Started)** - Your first Matter device implementation
- **[State Management](State-Management)** - Reading and updating device state
- **[Monitoring External Changes](Monitoring-External-Changes)** - Keep Matter devices in sync with physical devices
- **[Error Handling](Error-Handling)** - Telling a controller why a command failed
- **[Best Practices](Best-Practices)** - Recommended patterns and common pitfalls
- **[Advanced Patterns](Advanced-Patterns)** - Multi-component devices and custom implementations
- **[Customising Features](Customising-Features)** - Choosing a cluster's features yourself

### Reference
- **[API Reference](API-Reference)** - Complete API documentation
- **[Matter Types](Matter-Types)** - Type definitions and constants
- **[Value Conversions](Value-Conversions)** - Converting between Matter values and standard units

### Device Reference
Detailed examples for most supported device types:
- **[Lighting Devices (§4)](Section-4-Lighting)** - On/Off, Dimmable, Colour Temperature, and Colour Lights
- **[Smart Plugs/Actuators (§5)](Section-5-Smart-Plugs)** - On/Off Outlets
- **[Switches & Controllers (§6)](Section-6-Switches)** - On/Off Switches and Generic Switches (buttons)
- **[Sensors (§7)](Section-7-Sensors)** - Air Quality, Contact, Occupancy, Light, Temperature, Humidity, Smoke/CO, and Leak
- **[Closure Devices (§8)](Section-8-Closure)** - Door Locks, Window Blinds, and Venetian Blinds
- **[HVAC (§9)](Section-9-HVAC)** - Thermostats and Fans
- **[Robotic Devices (§12)](Section-12-Robotic)** - Robotic Vacuum Cleaners
- **[Appliances (§13)](Section-13-Appliances)** - Room Air Conditioners
- **[Energy Devices (§14)](Section-14-Energy)** - EV Chargers, Water Heaters, Solar Power, Home Batteries and Electricity Meters
- **[Closure and Media Devices](Closure-and-Media-Devices)** - Closures (garage doors, gates), Media Players and Speakers
- **[Custom Devices](Custom-Devices)** - Power Strip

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

### Coming from HAP?

If you're familiar with HomeKit Accessory Protocol (HAP):

|     HAP Concept      |  Matter Equivalent  | Description                                    |
|:--------------------:|:-------------------:|------------------------------------------------|
|    **Accessory**     |    **Endpoint**     | The device (one tile in Home app)              |
|     **Service**      |     **Cluster**     | A capability (Lightbulb, Switch, etc.)         |
|  **Characteristic**  |    **Attribute**    | A property (On, Brightness, Temperature, etc.) |

The main difference: Matter uses a **declarative configuration** approach (define everything upfront) instead of HAP's object-oriented approach (add services, set characteristics).
