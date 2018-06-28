[original ballot](http://build.fhir.org/ig/HL7/ImmunizationFHIRDS/cdsi-patient.html)

The structure is derived from [Patient](http://hl7.org/fhir/STU3/patient.html)

| Mandatory | Prohibited |
| --------- | ---------- |
| gender    | identifier |
| birthDate | active |
|           | name |
|           | telecom |
|           | address |
|           | maritalStatus |
|           | multipleBirth |
|           | photo |
|           | contact |
|           | animal |
|           | communication |
|           | generalPractictioner |
|           | managingOrganization |
|           | link |

## Discussion Items

Choice to make: Send the patient object or just define the operation to have birth date and gender? 

Discussion: It's probably best to keep it as a Patient resource since all the other parameters are dependent on a reference to this resource. Thinking it's best to continue to profile this down so that only the fields we need are sent. It's a pain for developers to have to make a new resource, but we really don't want the other info being sent. 