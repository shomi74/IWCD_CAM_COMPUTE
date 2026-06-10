# Design Review Notes

## Key Design Direction

For the IWCD-only version, keep the PoE input path and remove external non-PoE 48V input circuitry unless a debug/variant connector is explicitly needed.

## Keep

- RJ45 PoE input
- PoE magnetics
- PoE rectification/protection
- isolated PoE DC/DC stage
- 12V system rail
- 5V CM5 rail
- CM5 module
- USB3 camera interface
- USB2 OTG/service port

## Remove / DNP for IWCD-only

- external generic 48V barrel/Molex input, if not needed
- source-selection 0R links between PoE and non-PoE source
- Murata/external-DC-only path, if it belongs to Hyper-K variant

## Add / Review

- correct MagJack center-tap and PoE bridge wiring
- PoE input protection
- Ethernet ESD/chassis strategy
- USB2/USB3 ESD protection
- USB VBUS protection
- clear high-speed routing notes
- controlled impedance stack-up
