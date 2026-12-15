# NetworkTokenEnrollmentBusinessIdentificationType

Visa's business identification types, without the personal IDs (`SSN`,
`SIN`) and `BID`, which requires contacting Visa first.

## Example Usage

```python
from gr4vy.models import NetworkTokenEnrollmentBusinessIdentificationType

# Open enum: unrecognized values are captured as UnrecognizedStr
value: NetworkTokenEnrollmentBusinessIdentificationType = "ABN"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"ABN"`
- `"ACN"`
- `"BIN"`
- `"BIR"`
- `"BN"`
- `"BRN"`
- `"BRNO"`
- `"CL"`
- `"CLN"`
- `"CNPJ"`
- `"CORPORATE_NUMBER"`
- `"CR"`
- `"CUIT"`
- `"EDRPOU"`
- `"EIN"`
- `"HKBR"`
- `"INI"`
- `"NATIONAL_ID"`
- `"NIB"`
- `"NID"`
- `"NZBN"`
- `"PAN"`
- `"RFC"`
- `"RNC"`
- `"RUC"`
- `"RUT"`
- `"TC"`
- `"UEN"`
- `"USCI"`
- `"VAT"`
