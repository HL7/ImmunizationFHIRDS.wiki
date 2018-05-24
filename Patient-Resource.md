[original ballot](http://build.fhir.org/ig/HL7/ImmunizationFHIRDS/cdsi-patient.html)

The structure is derived from [Patient](http://hl7.org/fhir/STU3/patient.html)

The following fields are to be removed:
* identifier
* active
* name
* telecom
* address
* maritalStatus
* multipleBirth
* photo
* contact
* animal
* communication
* generalPractictioner
* managingOrganization
* link

The following fields are to be required:
* gender
* birthDate

Choice to make: Send the patient object or just define the operation to have birth date and gender? 