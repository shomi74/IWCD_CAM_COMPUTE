# System Requirements

## Functional Requirements

The IWCD_CAM_COMPUTE board shall:

- accept PoE+ input as the baseline IWCD power source
- support PoE++ compatibility if required by power budget
- provide Ethernet communication to the CM5
- provide USB3 interface to the camera
- provide USB2 OTG/service interface for CM5 bring-up and flashing
- generate required internal power rails for CM5 and peripherals
- integrate with the IWCD_CAM_CTRL board
- support deployment inside a constrained camera housing

## Power Requirements

The board shall treat the PoE input bus as:

```text
PoE+ / PoE++ nominal bus: 50–57V DC
```

The design shall not rely on generic 48V assumptions unless an external DC input variant is intentionally added.

## Interface Requirements

- Ethernet / PoE input through RJ45 with magnetics
- USB3 camera port
- USB2 OTG / service port
- inter-board interface to IWCD_CAM_CTRL
- test points for major rails

## Reliability Requirements

- stable CM5 boot
- stable Ethernet link
- stable USB3 camera enumeration
- acceptable thermal performance
- controlled bring-up sequence
- EMI-aware layout and grounding
