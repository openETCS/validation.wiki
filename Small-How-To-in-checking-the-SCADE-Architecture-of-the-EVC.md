# Short Verification of Architecture and Traceability

Current grooming issue https://github.com/openETCS/validation/issues/305

Inside the grooming issue the **SCADE module** to be verified is groomed.
The **SCADE module** describes a set of packages and its sub-components inside SCADE to be verified.
The SCADE module is further described inside the ADD document, see setp 1.

# Steps to perform

## Step 1: Get the current "Architecture and Design Document"
The current document ist found in the modeling repository:

https://github.com/openETCS/modeling/tree/master/openETCS%20ArchitectureAndDesign/D3.5.3
The current document ist found via an ERA direct download link:

## Step 2: Get the current Subset-026 v.3.3.0

http://www.era.europa.eu/Document-Register/Documents/Index004%20-%20SUBSET-026.zip

## Step 3:  Get the current Verification Template Table
The current document is found in the validation repository:

https://github.com/openETCS/validation/blob/master/DescriptionOfWork/openETCS_testmodel_scrum_workdistribution.ods

Extend the table behind column  by 'on-board' by the columns:

- "not relevant for EVC but for:" - This column is a classification from the verifyer. If the requirement according to the current architecture is part of the OBU but not part of the EVC another entity to be expected to cover the requirement is entered here. This estimation needs to be acknowledged by the architecture.
- "SRS requirement" (optional) - a copy of the requirement from the SRS is an optional help for the verifyer. It represents a copy of the referenced requirement.
- "SCADE path to element" - List all SCADE paths of referenced elements including the full package path. You can find the SCADE reference in **Properties->General->Path**
- "findings in OETCS/WP3/D3.5.3 / Scade or result" 
  - in case there are no findings, enter "no findings"
  - if the requirement is not covered at all, enter "the requirement is not covered"
  - if the requirement is not completely covered in this module but completely or partially covered by another module, enter "the requirement is not fully covered by **Name of module**, but see **name of other package**"
  - if an expected input is not available, enter "expected Input: **Name of input form SRS** not handled by module: **name of module**"
  - if an expected input is not available, enter "expected Output: **Name of output form SRS** not handled by module: **name of module**"


- Classification





