## Introduction

The WHO IG Template (ig-template-who) is a FHIR Implementation Guide template that
defines the layout, look and feel of FHIR Implementation guides (IG) that are
intended to be published using the [HL7 FHIR Implementation Guide Publisher](https://confluence.hl7.org/display/FHIR/IG+Publisher+Documentation).
This template extends [CQ Framework's FHIR Content Implementation Guide template](https://github.com/cqframework/cqf-content-ig-template)
which ultimately extends the base [HL7 FHIR IG template](https://github.com/HL7/ig-template-base). The package name for this template is who.fhir.template.

Documentation on how FHIR IG Publisher Templates are defined and consumed can be found [here](https://wiki.hl7.org/FHIR_IG_publisher_templates)

## Lineage
The WHO IG Template's immediate base is the CQ Framework content IG template. The full lineage - traced back to fhir.base.template - is represented below:

```
├── fhir.base.template (https://github.com/HL7/ig-template-base)
│   ├── cqf.fhir.template (https://github.com/cqframework/cqf-ig-template)
│   │   ├──  cqf.fhir.content.template (https://github.com/cqframework/cqf-content-ig-template)
│   │   │   ├── who.fhir.template (https://github.com/who-int/ig-template-who)
```
## Usage
You should be somewhat familiar with the construction and consumption of [FHIR IG publisher templates](https://wiki.hl7.org/FHIR_IG_publisher_templates). To leverage this template in your Implementation Guide, just declare it as the IG's template, by setting the 'template' setting in the ig.ini file of your IG like the following example:
```
[IG]
ig = input/core.xml
template = who.fhir.template
usage-stats-opt-out = false
copyrightyear = 2019+
license = CC0-1.0
version = 0.1.0
ballotstatus = CI Build
fhirspec = http://hl7.fhir.org/fhir/R4
```
Your implementation guide must satisfy the requirements described in the following 'Requirements' section. If it does not meet these requirements, the publisher build will fail.

## Requirements
In addition to defining the styling and layout that will be applied when your IG is rendered, the template introduces a few requirements for how your Implementation Guide should be defined and organized.

### Directory Structure
When the IG publisher loads the IG and the resources contained in it, it looks for those resource definitions in specific locations. These locations are registered in the template and so it's required that your resource files be located in expected directories. This directory structure is defined in the cqf-ig-template template and the WHO template adopts and does not modify the expectations defined for that template. Those expectations are documented [here](https://github.com/cqframework/cqf-ig-template/wiki/Directory-Convention)

### Files
In addition to the expectation that your IG contain certain directories and place resource files there, the following files are also required:

```
/ig.ini
/input/ignoreWarnings.txt
/input/yourigname.xml
```

### Getting Started
See the [Quick Start](https://github.com/who-int/ig-template-who/wiki/Quick-Start) page for a guide on how to start a new IG that uses this template.
