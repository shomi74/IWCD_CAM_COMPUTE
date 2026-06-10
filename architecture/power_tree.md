# Power Tree

## IWCD PoE Power Tree

```text
PoE+ / PoE++ Source
        ↓
RJ45 Magnetics
        ↓
Bridge / PoE Rectification
        ↓
V_POE_BUS ≈ 50–57V
        ↓
PoE DC/DC Converter
        ↓
V12_MAIN
        ↓
V5_CM5
```

## Notes

- Target at least PoE+.
- Consider PoE++ if camera + CM5 + peripherals exceed PoE+ budget.
- Add test points for V_POE_BUS, V12_MAIN, V5_CM5, and GND.
- Add protection and EMI filtering close to the input stage.
