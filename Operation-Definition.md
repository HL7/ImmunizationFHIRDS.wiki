[original ballot](http://build.fhir.org/ig/HL7/ImmunizationFHIRDS/cdsi-operation.html)

OPERATION: CDS-Immunization Forecast

This is a Clinicial Decision Support Immunization Forecast Request operation. It provides a standardized request and response interfaces to Immunization Forecasters.

URL: [base]/Parameters/$cds-immunization-forecast

Parameters

| Use | Name | Cardinality | Type | Documentation | 
| ------------- | ------------- | ------------- | ------------- | ------------- |
| IN | assessmentDate | 1..1 | [date](http://build.fhir.org/datatypes.html#date) |  The date on which to assess the forecast | 
| IN | patient | 1..1 | [Patient](Patient-Resource) | Patient information (only gender and birthDate) | 
| IN | immunization | 0..* | [Immunization](Immunization-Resource) | Patient immunization history | 
| IN | observation | 0..* | [Observation](Observation-Resource) | Observation (lab or flags) | 
| OUT | evaluation | 0..* | [Immunization Evaluation](Immunization-Evaluation) | Immunization evaluation |
| OUT | recommendation | 1..1 | [Immunization Recommendation](Immunization-Recommendation-Resource)  | Patient immunization history |

### Suggested Additions

* Contraindications
* Immunity
* (Research) Perhaps need a way indicate which "observations" (Contraindications/Immunity) were not considered during evaluation/forecast. (Consider, meaning that it was considered whether or not it effects the schedule.) Good to ask the CDS work group. 

Might be able to do these through observations. 

Here is a document of codes that HLN has put together. [Google Doc](https://docs.google.com/document/d/1xv9GWlYSbx5w42dh2ThlS5zNhfGjlJf0dwFy2MLYnrU/edit?usp=sharing)

Here are the codes HLN currently uses: [Google Doc](https://docs.google.com/spreadsheets/d/1sQj73fp3HKvUFfkNUiDn578aHyhzuoPFI_BwQc-LtJU/edit?usp=sharing)