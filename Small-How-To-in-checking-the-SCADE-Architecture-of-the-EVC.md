# Short Verification of Architecture and Traceability

This verification is - due to time constraints - only covering the direction Subset-026 --> SCADE model.

Current grooming issue https://github.com/openETCS/validation/issues/305

Inside the grooming issue the **SCADE module** to be verified is groomed.
The **SCADE module** describes a set of packages and its sub-modules inside SCADE to be verified.
The SCADE module is further described inside the ADD document, see setp 1.

# Steps to perform:

## Step 1: Get the current "Architecture and Design Document" (ADD) and SCADE model
The current ADD document is found in the modeling repository:

https://github.com/openETCS/modeling/tree/master/openETCS%20ArchitectureAndDesign/D3.5.3

The current document ist found via an ERA direct download link:

Inside the ADD Document the mapping of the module to the requirement ist found. The developer has entered the requirements claimed to be covered in the section **Input Documents**.

The current SCADE model is found in the modeling repository:

https://github.com/openETCS/modeling/blob/master/model/Scade/System/OBU_PreIntegrations/openETCS_EVC/openETCS_EVC.etp


## Step 2: Get the current Subset-026 v.3.3.0

http://www.era.europa.eu/Document-Register/Documents/Index004%20-%20SUBSET-026.zip

## Step 3:  Get the current Verification Template Table
The current document is found in the validation repository:

https://github.com/openETCS/validation/blob/master/DescriptionOfWork/openETCS_testmodel_scrum_workdistribution.ods

Fork the validation repository as described in https://github.com/openETCS/validation .

Copy the verification template to your folder inside your VnV user Story.
Save the file to your local fork of the validation repository:

e.g. validation/tree/master/VnVUserStories/VnVUserStoryDLR/05-Work/ArchitectureVerification/_name of module_

Please rename the file to read: ```openETCS_architectureverification_``` + _name of module_ +  ```.ods```


## Step 4: Add required columns to the template:

Add the following columns (after column _on-board_) to the table:

- not relevant for EVC but for:
- allocated SCADE component
- allocated SysML architecture component (deriving from ReqCycle to SRS traceability *.csv export, Column:"AchrictectureVerification")
- SRS requirement
- findings in OETCS/WP3/D3.5.3 / Scade or result
- Classification

## Step 5: Mark requirements claimed to be covered by module

Mark the requirements (rows) that the developer claims to have covered by the model as described inside the ADD document by entering the _name of module_ into the column **allocated SCADE component**. Only enter the _name of module_ in columns having the column **on-board** marked with an ```x```.

## Step 6: Evaluate the level of architecture and fill out the columns

Looking at the SCADE model, evaluate the level of architecture as described in the SysML architecture model inside the ADD document and mapping the SysML components to the requirements inside ReqCycle.

Export the *.csv table with the SysML to Requirements traceability and add it to the excel table inside the column: SysML model element link to "AchrictectureVerification" coming from ReqCycle .

The link form the ADD document to the SCADE model follows the convention:
- Each folder mentioned inside _Link to SCADE model_ contains only one *.etp file and several dependant *.xscade files. This *.etp file contains the described module.
- Each model component being described in a dedicated subchapter inside the ADD document is part of the architecture.
- Each model element being listed inside the description of the ADD document is part of the architecture.

Check marked requirements against ADD document and SCADE model and fill out the columns:

- **not relevant for EVC but for:** - This column is a classification from the verifyer. If the requirement according to the current architecture is part of the OBU but not part of the EVC another entity to be expected to cover the requirement is entered here. This estimation needs to be acknowledged by the architecture. If this column is filled out, besides the acknowledgement from the architecture, no further step below is to be performed. The functionality is considered to be 'out of scope of the EVC'.
- **SRS requirement** (optional) - a copy of the requirement from the SRS is an optional help for the verifyer. It represents a copy of the referenced requirement.
- **SCADE path to element** - List all SCADE paths of referenced elements including the full package path. You can find the SCADE reference in **Properties->General->Path**
- **findings in OETCS/WP3/D3.5.3 / Scade or result** 
  - if in any case the module is <u>only covering part of the requirement</u>, enter "the requirement is not fully covered by _name of module_"
  - if an <u>expected input</u> is not available, enter "expected Input: _name of input form SRS_ not handled by module: _name of module_"
  - if an <u>expected functionality</u> is not available, enter "expected functionality: _Name from the SRS_ nit handled by module: _name of module_".
  - if an <u>expected ouput</u> is not available, enter "expected Output: _name of output form SRS_ not handled by module: _name of module_"
  - in case there are <u>no findings</u> and the requirement is <u>fully covered on architecture level</u>, enter "no findings"
  - if the <u>requirement is not covered at all</u>, enter "the requirement is not covered"
  - if the requirement is <u>not completely covered</u> in this module but completely or partially <u>covered by another module</u>, enter "the requirement SUBSET-026-_number of requirement_ is not fully covered by _name of module_, see _name of other package_"

- **Classification** - sums up the further steps
  - If some input, output or functionality is missing, enter "grooming of _module name_ is required"
  - If some input, output or functionality is wrong, enter "correction of _module name_ is required"
  - If module completely or partially <u>covered by another module</u> enter "grooming of _module name_ with _other module name_ is required"

## Step 7: Upload your work for review
```git add openETCS_architectureverification_``` + _name of module_ +  ```.ods```
```git commit -m "Architecture Verification of _module name"```

Ask review partner to review the work.
 
## Step 8: Create pull request

Via Github create pull request for your work adding the documents.

e.g.  https://github.com/openETCS/validation/compare/master...MarcBehrens:master







