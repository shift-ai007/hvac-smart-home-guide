# Setting Up Alexa Routines for HVAC Control

## Prerequisites

- Amazon Echo or Alexa-enabled device
- Smart thermostat linked to your Alexa account
- Amazon Alexa app on your phone

## Basic Voice Commands

Once your thermostat is linked, these commands work immediately:

```
"Alexa, set the thermostat to 76 degrees"
"Alexa, what's the indoor temperature?"
"Alexa, turn up the AC" (lowers temperature by 2°F)
"Alexa, turn down the AC" (raises temperature by 2°F)
"Alexa, set thermostat to cool mode"
```

## Creating an HVAC Routine

### Morning Cool-Down Routine

**Goal**: Pre-cool the house before you wake up so it's comfortable.

1. Open the Alexa app → More → Routines → (+) button
2. **When this happens**: Schedule → 5:30 AM, Every Day
3. **Add action**:
   - Smart Home → Thermostat → Set to 74°F
   - Smart Home → Thermostat → Set mode to Cool
4. **Add action** (optional):
   - Alexa Says → "Good morning. AC is set to 74 degrees."
5. Save

### Leaving Home Routine

**Goal**: Save energy when nobody's home.

1. **When this happens**: Voice → "Alexa, I'm leaving"
2. **Add actions**:
   - Smart Home → Thermostat → Set to 80°F
   - Smart Home → Lights → All Off
   - Smart Home → Smart Plugs → Turn off fans
3. Save

### Coming Home Routine

**Goal**: Start cooling before you walk in the door.

1. **When this happens**: Voice → "Alexa, I'm coming home"
   OR use location-based trigger (requires Alexa app location access)
2. **Add actions**:
   - Smart Home → Thermostat → Set to 74°F
   - Wait → 5 minutes
   - Alexa Says → "Welcome home. Cooling to 74 degrees."
3. Save

### Bedtime Routine

**Goal**: Optimize for sleep comfort.

1. **When this happens**: Voice → "Alexa, good night"
2. **Add actions**:
   - Smart Home → Thermostat → Set to 76°F
   - Smart Home → Bedroom Fan → Turn On
   - Smart Home → Lights → All Off
   - Sounds → Sleep Sounds → Rainforest (optional)
3. Save

### Hurricane Prep Routine

**Goal**: Prepare for power loss.

1. **When this happens**: Voice → "Alexa, hurricane mode"
2. **Add actions**:
   - Smart Home → Thermostat → Set to 72°F (pre-cool while you have power)
   - Alexa Says → "Pre-cooling to 72. Remember to secure the outdoor unit."
   - Messaging → Send notification to your phone
3. Save

## Advanced: Sensor-Based Routines

### Temperature-Triggered Routine

If you have an Ecobee with room sensors or standalone temperature sensors:

1. **When this happens**: Smart Home → Sensor → Temperature rises above 80°F
2. **Add actions**:
   - Smart Home → Thermostat → Set to 74°F
   - Notification → "Indoor temp exceeded 80°F — AC activated"

### Motion-Based (Guest Room)

1. **When this happens**: Smart Home → Motion Sensor → Motion detected in Guest Room
2. **Add actions**:
   - Smart Home → Thermostat → Set to 74°F (lower from away-mode temp)
   - Wait → 2 hours
   - Smart Home → Thermostat → Set to 78°F (if no more motion)

## Tips for South Florida

- **Set your "away" temp to 80°F, not higher**: Florida humidity can damage furniture and cause mold if the AC is fully off
- **Use the "eco" or "away" mode** on your thermostat instead of turning AC off completely
- **Peak hours (2–7 PM)**: Create a routine that raises the temp 2°F during peak to save on FPL rates
- **Rainy season**: Humidity spikes during afternoon storms — consider a humidity-triggered routine if your thermostat reports humidity
