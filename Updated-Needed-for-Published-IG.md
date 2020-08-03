# Patterns
## Patterns we want implementers to use
The patterns we want implementers to use are in this [PPT](https://github.com/HL7/davinci-pdex-plan-net/blob/master/fsh/ig-data/input/images/patterns.pptx).
## HealthcareService
All organizationAffiliations and PractitionerRoles generated should also generate and reference a healthcareservice.   Most of the key fields in the healthcareservice, practitionerrole and organizationaffiliation have new value set bindings to facilitate search.
## Pharmacy Network Patterns
This is the most egregious problem with the current RI.
Reference [slide #6](https://github.com/HL7/davinci-pdex-plan-net/blob/master/fsh/ig-data/input/images/patterns.pptx)
The current code generation omits the healthcare service.
## Specialties vs certifications
I think the RI gets these wrong.  I will review.


