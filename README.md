# Compact Two-Rail Robot Power Board

**Status:** Design · **Category:** Robotics

3 x 3 in power stage taking a 4S LiPo down to 12.2 V for the motor HAT and 5 V for pan/tilt servos.

## Hardware
- 4S 1500 mAh LiPo (~14 V)
- Buck converter set to 12.2 V
- Separate 5 V servo regulator

## Features
- Isolated servo rail to avoid Pi brownouts

## Next steps
- [ ] Final layout and wiring diagram

## Secrets
Wi-Fi, MQTT, API keys and tokens live in a git-ignored `.env` (see `.env.example`) — never in committed code.

---
Part of the [Sages Colorado project portfolio](https://sagescolorado.github.io/).
