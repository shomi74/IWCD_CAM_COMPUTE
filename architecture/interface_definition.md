# Interface Definition

## External Interfaces

| Interface | Purpose |
|---|---|
| RJ45 PoE | Power + Ethernet network |
| USB3 Type-A | Camera data interface |
| USB2 OTG | CM5 service / flashing |
| Control Header | Interface to IWCD_CAM_CTRL |

## Internal Rails

| Net | Description |
|---|---|
| V_POE_BUS | Rectified PoE bus, nominal 50–57V |
| V12_MAIN | 12V system rail |
| V5_CM5 | 5V rail for CM5 |
| GND | System reference |

## IWCD_CAM_CTRL Interface

The compute board should provide communication and/or service connectivity to the IWCD_CAM_CTRL board, depending on final system architecture.
