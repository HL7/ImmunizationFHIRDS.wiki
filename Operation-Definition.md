[original ballot](http://build.fhir.org/ig/HL7/ImmunizationFHIRDS/cdsi-operation.html)

OPERATION: CDS-Immunization Forecast

This is a Clinicial Decision Support Immunization Forecast Request operation. It provides a standardized request and response interfaces to Immunization Forecasters.

URL: [base]/Parameters/$cds-immunization-forecast

Parameters

| Use | Name | Cardinality | Type | Binding | Documentation | 
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| IN | assessmentDate | 1..1 | date |  | The date on which to assess the forecast | 
| IN | patient | 1..1 | [Patient](http://build.fhir.org/ig/HL7/ImmunizationFHIRDS/cdsi-patient.html) |  | Patient information (only gender and birthDate) | 
| IN | immunization | 0..* | [Immunization](http://build.fhir.org/ig/HL7/ImmunizationFHIRDS/cdsi-immunization.html) |  | Patient immunization history | 
| OUT | recommendation | 1..1 | [ImmunizationRecommendation](http://build.fhir.org/ig/HL7/ImmunizationFHIRDS/cdsi-immunizationrecommendation.html) |  | Patient immunization history
