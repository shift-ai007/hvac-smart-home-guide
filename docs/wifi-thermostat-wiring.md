# WiFi Thermostat Wiring Guide for Florida Homes

## Common Wiring Configurations

### 4-Wire System (No C-Wire) — Common in Older Florida Homes

Many Florida homes built before 2000 only have 4 wires at the thermostat:

```
Thermostat Terminal    Wire Color    Connects To
R (power)              Red           24V transformer hot
Y (cooling)            Yellow        Compressor contactor
G (fan)                Green         Indoor blower relay
W (heat)               White         Heat strip relay / heat pump aux
```

**Problem**: Smart thermostats need constant 24V power via a C-wire. Without it, they rely on "power stealing" from the R wire, which can cause:
- Intermittent shutdowns
- Clicking sounds from the relay
- System short-cycling

### Solutions for Missing C-Wire

**Option 1: C-Wire Adapter (Easiest)**

Devices like the Venstar Add-A-Wire or the adapter included with Ecobee install at the air handler and repurpose an existing wire.

```
At the thermostat:
- Existing 4 wires connect normally
- Adapter module creates a virtual C connection

At the air handler:
- Adapter wires between the control board and thermostat cable
- No new wire pulling required
```

**Option 2: Use the G Wire as C (Works but has tradeoff)**

```
Steps:
1. At the air handler, move the G wire from G terminal to C terminal
2. At the thermostat, connect former G wire to C
3. Jumper Y to G on the air handler control board

Tradeoff: Fan only runs when compressor runs.
In Florida this rarely matters since AC runs almost constantly,
but you lose independent fan-only mode.
```

**Option 3: Run a New Wire (Best but most work)**

Running a new 18/5 thermostat cable from the air handler to the thermostat location gives you a dedicated C wire and a spare. This is the recommended approach for heat pump systems where repurposing wires can cause issues.

### 5-Wire System — Standard Modern Installation

```
Thermostat Terminal    Wire Color    Connects To
R (power)              Red           24V hot
Y (cooling)            Yellow        Compressor
G (fan)                Green         Blower
W (heat)               White         Aux heat / emergency heat
C (common)             Blue          24V common (return)
```

This is plug-and-play for any smart thermostat.

### Heat Pump System — 6+ Wires

```
Thermostat Terminal    Wire Color    Connects To
R (power)              Red           24V hot
Y (cooling)            Yellow        Compressor
G (fan)                Green         Blower
O/B (reversing)        Orange        Reversing valve
W/AUX (aux heat)       White         Emergency/auxiliary heat strips
C (common)             Blue          24V common
```

**Critical for heat pumps**: The O/B wire controls the reversing valve. In Florida:
- Most heat pumps energize O in cooling mode (Carrier, Bryant, Payne)
- Trane/American Standard energize B in heating mode
- Setting this wrong in your thermostat means heating when it should cool

## Wire Gauge and Distance

| Distance (thermostat to air handler) | Recommended Gauge |
|--------------------------------------|-------------------|
| Up to 50 feet                        | 18 AWG (standard) |
| 50–100 feet                          | 16 AWG            |
| Over 100 feet                        | 14 AWG            |

**Florida note**: In attic runs, use CL2 or CL2R rated cable. Florida attics can reach 150°F+ in summer. Standard thermostat wire is rated for 105°C (221°F), which is adequate, but avoid running alongside hot water pipes or near radiant barriers.

## Testing Your Wiring

Before connecting a smart thermostat:

1. **Label every wire** before disconnecting the old thermostat
2. **Take a photo** of the old thermostat wiring
3. **Test voltage** between R and C (should read 24–28V AC)
4. **Check for shorts**: no wire should read continuity to another at the thermostat end while disconnected from the air handler
5. **Verify wire count**: count wires at both ends — sometimes extra wires are tucked into the wall, unused

## Troubleshooting After Installation

| Problem | Check |
|---------|-------|
| Thermostat powers on but AC won't start | Y wire connection at both ends |
| Fan won't turn on independently | G wire or fan relay setting in thermostat |
| Heat pump stuck in heating mode | O/B setting reversed in thermostat config |
| "No power" error on thermostat | C wire connection, check for blown fuse on air handler board |
| Thermostat resets randomly | Voltage drop — likely needs a true C wire, not power stealing |
