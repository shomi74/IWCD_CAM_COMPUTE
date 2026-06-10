# Bring-Up Checklist

## Before Power

- inspect RJ45/MagJack orientation
- check PoE bridge rectifier orientation
- verify no short on V_POE_BUS
- verify no short on V12_MAIN
- verify no short on V5_CM5
- confirm CM5 is not inserted for first rail checks

## Stage 1 — PoE Input

- connect current-limited PoE injector or known-good PoE+ source
- verify PoE negotiation/injection behavior
- measure V_POE_BUS

## Stage 2 — 12V Rail

- verify V12_MAIN output
- check ripple and startup
- check converter heating

## Stage 3 — 5V Rail

- verify V5_CM5 without CM5
- confirm startup and ripple

## Stage 4 — CM5 Boot

- insert CM5
- verify boot
- check current draw
- verify Ethernet link

## Stage 5 — USB Interfaces

- verify USB2 OTG/service
- verify USB3 camera enumeration
- test sustained camera data transfer
