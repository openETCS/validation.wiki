** TODO <2014-03-26 Mi> Telephone conference on Testing: Verification and Validation level 2 kickoff
#+STARTUP: 2nd Level VnV Kickoff
26th of March starting at 11h00 to 12h30
Via gotomeeting https://global.gotomeeting.com/meeting/join/334291797
                Scrum Master for the second level VnV will be: Bernd Hekele
*** Details/ some topic: 
      1. [ ] How to organize the backlog?
      2. [ ] How to set up concurrent verification. 
	 - [ ] Provide verification for WP3: Check what WP3 modeled and provide test models.
	 - [ ] How to reach a close coupling of modeling and verification and validation?
	 - [ ] Does the Papyrus Model fit the modelling rules?
	 - [ ] Are the names unique?
	 - [ ] How to come to an easy way to conform to the modelling rules?
      3. [ ] Collect constraints on models.
      4. [ ] Linking the requirements that can be verified.
      5. [ ] Which part of the openETCS tool chain is usable for verification purposes?
      6. [ ] Provide as soon as possible usable verification models to WP3.
*** 3 Level of Verification
      1. Level: Key Concepts
	 - Focus on tool completing the process on existing tools
      2. Level: Refinement of concepts, design and implementation
      3. Level: optimization and deployment
	 - Optimization of existing verification and validation ways
	 - Focus on documentation and reuse-ability

*** Different Tasks:
**** Strategy Work/ Standardization:
***** create Use Cases
	- [ ] write black box use case scenario
	  - in bigger parts will be defined by Subset-076
	- [ ] write white box use case scenario
	  - new within openETCS
	- [ ] write use cases for every repetitive task within VnV
***** write documentation
      - [ ] write processes
	- [ ] Artifact Description
	  - a template and checklist for every type of artifact
	  - guidance for completing the artifacts
	  - checklist to ensure the quality of the artifact
	- [ ] other documentation to enable collaboration
***** write interface specifications (openETCS intern)
	- [ ] Test Specification Format
	  - [ ] Syntax
	  - [ ] Semantics
	  - [ ] Rules of good use
	- [ ] Exchange of DMI format
	- [ ] Exchange of laboratory interface format (Uni-Bremen & DLR)
***** write verification for transformations           
            | from \ to    | SysML            | System- Scade | B                | Petri-Nets          | Scade            | C-Code              | System-C                  |
            |--------------+------------------+---------------+------------------+---------------------+------------------+---------------------+---------------------------|
            | SysML        | -                | [2]           | Alexander Stante | [8] Laas            | via System-Scade | Jan Peleska         | Alexander nitsch [4]      |
            |--------------+------------------+---------------+------------------+---------------------+------------------+---------------------+---------------------------|
            | System-Scade | [1]              | -             |                  |                     | [3]              |                     |                           |
            |--------------+------------------+---------------+------------------+---------------------+------------------+---------------------+---------------------------|
            | B            | [5]              |               | -                |                     |                  | provided by ClearSy |                           |
            |--------------+------------------+---------------+------------------+---------------------+------------------+---------------------+---------------------------|
            | Petri-Nets   | ?                |               |                  | -                   |                  |                     |                           |
            |--------------+------------------+---------------+------------------+---------------------+------------------+---------------------+---------------------------|
            | Scade        | via System Scade | [7]           |                  | Christian Stahl [6] | -                | inside              | evaluation pending by URO |
            |--------------+------------------+---------------+------------------+---------------------+------------------+---------------------+---------------------------|
            | C-Code       | ?                |               |                  |                     |                  | -                   |                           |
            |--------------+------------------+---------------+------------------+---------------------+------------------+---------------------+---------------------------|
            | System-C     | ?                |               |                  |                     |                  | already C++         | -                         |
            |--------------+------------------+---------------+------------------+---------------------+------------------+---------------------+---------------------------|
     [1] Already existing but additional files appear here 
     [2] Here the consistency checks are needed within the Eclipse ValidationFramework
     [3] Already existing and provided by ESTEREL 
     [4] via Acceleo
     [5] Alexander Stante: Would be an additional task
     [6] Behavioral properties: Only message flows are considered and transform SCADE (lustre) to petri nets using abstraction techniques
     [7] Back propagation is planned to be released by ESTEREL
     [8] Reduced scope of behavioral model
     - [ ] write consistency checks on artifact itself
      - [ ] update Verification and Validation Plan
**** Verification Work:
      - [ ] Requirement Analysis
      - [ ] System Analysis
      - [ ] Testing
	- [ ] write Test Specification
	- [ ] execute Test Specification
	- [ ] evaluate executed tests
      - [ ] Behavioral testing done on SysML or SCADE level?
	- How to trace the results of the verification fomr SysML to scade
	  - Scade does model checking on c-code and shows error on model level @Christian Stahl @Marc
	- [ ] Update/ revive the Tools Artifacts Matrix @Jan @Marc
      - [ ] Verify Artifacts by manual means
	- [ ] Conformity
	- [ ] Assessment on Conformity
	- [ ] Coverage
	- [ ] Assessment of Coverage
      - [ ] Verify Artifacts by automatic means
      - [ ] System Acceptance
**** Reviews
      - [ ] Schedule Review (Model Verification)
      - [ ] Architecture review (Model Verification)
      - [ ] Code review (Code verification)
      - [ ] Process review (Safety)
      - [ ] Risk review (safety)
      - [ ] Project Result Reviews (Internal Assessment)
**** Validation Work
      - [ ] Working on the perimeter on the system
	- [ ]  National Rules
	- [ ] Where does the system end
	  - [ ] what can the rest of the world replaced with to the system
      - [ ] Preparing the demonstrator data
	- [ ] Track description formalization
	- [ ] Formalization of a minimum set of national rules
**** Safety Work
      - Identify safety and reliability requirements
      - Write hazard and risk analysis
      - Provide feedback to development
**** Assessment of VnV Results
     - In principle for valid VnV results there has to be at least a second opinion
     - Assess Verification and Validation results (German: Fachprüfung)
     - The Assessment of the results becomes part of the result 
*** Timeline
**** Deliverables
The Milestone will be a quality gate to D4.3.x
*****    M4.3.1 Model Based Verification    
	 due Q3 2014
*****    M4.3.2 Code Based Verification
	 due Q3 2014
*****    M4.3.3 HRA
	 due Q3 2014
*****    M4.3.4 Internal Assessment
	 due Q4 2014
*****    D4.3.x 
         due 2015
*** Thank you
