## Value Conversions

Matter uses specific value ranges and formats for different attributes. This guide provides formulas for converting between Matter values and standard units.

### Brightness (Matter ↔ Percentage)

Matter uses 1-254 for brightness (0 is reserved for special cases).

```typescript
// To Matter (1-254)
const matterLevel = Math.max(1, Math.round((percent / 100) * 254))

// From Matter (to 0-100%)
const percent = Math.round((matterLevel / 254) * 100)
```

**Example:**
```typescript
// Convert 50% to Matter
const brightness = 50
const matterLevel = Math.max(1, Math.round((brightness / 100) * 254))
// Result: 127

// Convert Matter to percentage
const matterLevel = 127
const percent = Math.round((matterLevel / 254) * 100)
// Result: 50
```

### Hue (Matter ↔ Degrees)

Matter uses 0-254 for hue (representing 0-360 degrees).

```typescript
// To Matter (0-254)
const matterHue = Math.round((degrees / 360) * 254)

// From Matter (to 0-360°)
const degrees = Math.round((matterHue / 254) * 360)
```

**Example:**
```typescript
// Convert 180° (cyan) to Matter
const hue = 180
const matterHue = Math.round((hue / 360) * 254)
// Result: 127

// Convert Matter to degrees
const matterHue = 127
const degrees = Math.round((matterHue / 254) * 360)
// Result: 180
```

### Saturation (Matter ↔ Percentage)

Matter uses 0-254 for saturation (representing 0-100%).

```typescript
// To Matter (0-254)
const matterSat = Math.round((percent / 100) * 254)

// From Matter (to 0-100%)
const percent = Math.round((matterSat / 254) * 100)
```

**Example:**
```typescript
// Convert 75% saturation to Matter
const saturation = 75
const matterSat = Math.round((saturation / 100) * 254)
// Result: 191

// Convert Matter to percentage
const matterSat = 191
const percent = Math.round((matterSat / 254) * 100)
// Result: 75
```

### Colour Temperature (Mireds ↔ Kelvin)

Matter uses mireds (reciprocal megakelvin) for colour temperature. Typical range: 147-454 mireds (2200K-6800K).

```typescript
// To Mireds
const mireds = Math.round(1000000 / kelvin)

// From Mireds
const kelvin = Math.round(1000000 / mireds)
```

**Example:**
```typescript
// Convert 4000K (neutral white) to mireds
const kelvin = 4000
const mireds = Math.round(1000000 / kelvin)
// Result: 250

// Convert mireds to Kelvin
const mireds = 250
const kelvin = Math.round(1000000 / mireds)
// Result: 4000
```

**Common colour temperatures:**
- 2200K (warm/candle): 455 mireds
- 2700K (warm white): 370 mireds
- 4000K (neutral white): 250 mireds
- 5500K (daylight): 182 mireds
- 6800K (cool white): 147 mireds

### XY Colour (Matter ↔ Float)

Matter stores CIE XY colour coordinates as `value / 65536`, with a maximum of 65279 (about 0.996).

```typescript
// To Matter (0-65279)
const matterX = Math.min(65279, Math.round(floatX * 65536))
const matterY = Math.min(65279, Math.round(floatY * 65536))

// From Matter (to 0.0-1.0)
const floatX = matterX / 65536
const floatY = matterY / 65536
```

**Example:**
```typescript
// Convert XY (0.3, 0.4) to Matter
const x = 0.3
const y = 0.4
const matterX = Math.min(65279, Math.round(x * 65536)) // Result: 19661
const matterY = Math.min(65279, Math.round(y * 65536)) // Result: 26214

// Convert Matter to XY
const matterX = 19661
const matterY = 26214
const floatX = matterX / 65536 // Result: 0.3
const floatY = matterY / 65536 // Result: 0.4
```

### Temperature (Matter ↔ Celsius)

Matter stores temperature in hundredths of degrees Celsius.

```typescript
// To Matter (hundredths)
const matterTemp = Math.round(celsius * 100)

// From Matter
const celsius = matterTemp / 100
```

**Example:**
```typescript
// Convert 23.5°C to Matter
const temp = 23.5
const matterTemp = Math.round(temp * 100)
// Result: 2350

// Convert Matter to Celsius
const matterTemp = 2350
const celsius = matterTemp / 100
// Result: 23.5
```

### Percentage (Matter ↔ Standard)

Each cluster has its own scale. Always check the cluster specification.

#### Humidity (hundredths, 0-10000)

```typescript
const matterHumidity = Math.round(percent * 100) // 55% -> 5500
const percent = matterHumidity / 100
```

#### Battery (half-percent, 0-200)

```typescript
const batPercentRemaining = Math.round(percent * 2) // 80% -> 160
const percent = batPercentRemaining / 2
```

#### Fan speed (0-100)

```typescript
// fanControl.percentSetting is already a percentage
const percentSetting = percent
```

#### Controls (0-254)

```typescript
// To Matter (0-254)
const matterValue = Math.round((percent / 100) * 254)

// From Matter (to 0-100%)
const percent = Math.round((matterValue / 254) * 100)
```

### Window Covering Positions

Window coverings use 0-10000 (hundredths of a percent) for lift and tilt positions.

```typescript
// To Matter (0-10000 where 0 = fully open, 10000 = fully closed)
const matterPosition = Math.round(percent * 100)

// From Matter (to 0-100%)
const percent = matterPosition / 100
```

**Example:**
```typescript
// Convert 50% closed to Matter
const percent = 50
const matterPosition = Math.round(percent * 100)
// Result: 5000

// Convert Matter to percentage
const matterPosition = 5000
const percent = matterPosition / 100
// Result: 50
```

## Helper Functions

You can create reusable conversion functions:

```typescript
// Brightness conversions
function toMatterBrightness(percent: number): number {
  return Math.max(1, Math.round((percent / 100) * 254))
}

function fromMatterBrightness(level: number): number {
  return Math.round((level / 254) * 100)
}

// Colour temperature conversions
function kelvinToMireds(kelvin: number): number {
  return Math.round(1000000 / kelvin)
}

function miredsToKelvin(mireds: number): number {
  return Math.round(1000000 / mireds)
}

// Temperature conversions
function celsiusToMatter(celsius: number): number {
  return Math.round(celsius * 100)
}

function matterToCelsius(matterTemp: number): number {
  return matterTemp / 100
}
```

## Validation

Always validate that values are within valid ranges:

```typescript
// Brightness: 1-254
const level = Math.max(1, Math.min(254, matterLevel))

// Hue: 0-254
const hue = Math.max(0, Math.min(254, matterHue))

// Percentage: 0-100
const percentage = Math.max(0, Math.min(100, percent))

// Colour temperature: 147-454 mireds (varies by device)
const mireds = Math.max(147, Math.min(454, colorTemp))
```
