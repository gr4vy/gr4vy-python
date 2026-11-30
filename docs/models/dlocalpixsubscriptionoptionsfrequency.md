# DlocalPIXSubscriptionOptionsFrequency

Indicates the frequency unit for the subscription. Allowed values are: `WEEKLY`, `MONTHLY`, `QUARTERLY`, `SEMI_ANNUAL`, `ANNUAL`.

## Example Usage

```python
from gr4vy.models import DlocalPIXSubscriptionOptionsFrequency

# Open enum: unrecognized values are captured as UnrecognizedStr
value: DlocalPIXSubscriptionOptionsFrequency = "WEEKLY"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"WEEKLY"`
- `"MONTHLY"`
- `"QUARTERLY"`
- `"SEMI_ANNUAL"`
- `"ANNUAL"`
