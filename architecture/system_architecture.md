# System Architecture

```text
PoE+ / PoE++ Input
        ↓
RJ45 + Magnetics
        ↓
PoE Rectification / Protection
        ↓
50–57V PoE Bus
        ↓
Isolated PoE DC/DC Conversion
        ↓
12V System Rail
        ↓
12V → 5V CM5 Rail
        ↓
CM5 Compute Module
   ├── Ethernet Network Link
   ├── USB3 Camera Interface
   ├── USB2 OTG / Service Port
   └── Interface to IWCD_CAM_CTRL
```

The IWCD_CAM_COMPUTE board separates compute and high-speed communication from low-level hardware control. The IWCD_CAM_CTRL board handles camera power switching, sensors, motor control, and proximity input.
