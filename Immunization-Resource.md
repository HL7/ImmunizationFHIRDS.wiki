This profile builds on [Immunization](http://hl7.org/fhir/STU3/immunization.html).

| Element | Proposed Change |
| ------- | --------------- |
| vaccineCode | Vaccine Product Type (bind to CVX) |
| date | Change cardinality from 0..1 to 1..1 |
| manufacturer | Must be supported |
| expirationDate | Must be supported |
| doseQuantity | Must be supported |
| vaccinationProtocol | Must be supported |
| vaccinationProtocol . doseStatusReason | Must be supported |
