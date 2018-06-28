[original ballot](http://build.fhir.org/ig/HL7/ImmunizationFHIRDS/cdsi-operation.html)

OPERATION: CDS-Immunization Forecast

This is a Clinicial Decision Support Immunization Forecast Request operation. It provides a standardized request and response interfaces to Immunization Forecasters.

| Use | Name | Cardinality | Type | Binding | Documentation | 
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| IN | assessmentDate | 1..1 | date |  | The date on which to assess the forecast | 

URL: [base]/Parameters/$cds-immunization-forecast

## assessmentDate

Use: IN

Type: [date](http://build.fhir.org/datatypes.html#date)

Binding: 

Documentation: The date on which to assess the forecast

## patient

Use: IN

Cardinality: 1..1

Type: [Patient](http://build.fhir.org/ig/HL7/ImmunizationFHIRDS/cdsi-patient.html)

Binding:

Documentation: Patient information (only gender and birthDate)

## immunization

Use: IN

Cardinality: 0..*

Type: 

Binding: [Immunization](http://build.fhir.org/ig/HL7/ImmunizationFHIRDS/cdsi-immunization.html)

Documentation: Patient immunization history

## recommendation

Use: OUT

Cardinality: 1..1

Type: 

Binding: [ImmunizationRecommendation](http://build.fhir.org/ig/HL7/ImmunizationFHIRDS/cdsi-immunizationrecommendation.html)

Documentation: Patient immunization history
