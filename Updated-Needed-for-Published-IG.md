# Patterns
## Patterns we want implementers to use
The patterns we want implementers to use are in this [PPT](https://build.fhir.org/ig/HL7/davinci-pdex-plan-net/patterns.pptx).   I am currently updating the [examples](https://build.fhir.org/ig/HL7/davinci-pdex-plan-net/examples.html) to follow these patterns.
## HealthcareService
All organizationAffiliations and PractitionerRoles generated should also generate and reference a healthcareservice.   Most of the key fields in the healthcareservice, practitionerrole and organizationaffiliation have new value set bindings to facilitate search.
## Pharmacy Network Patterns
This is the most egregious problem with the current RI.
Reference [slide #6](https://build.fhir.org/ig/HL7/davinci-pdex-plan-net/patterns.pptx)
The current code generation omits the healthcare service.
## Specialties vs certifications
I think the RI gets these wrong.  I will review.


