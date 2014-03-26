
<div id="outline-container-2-4" class="outline-3">
<h3 id="sec-2-4"><span class="section-number-3">2.4</span> <span class="todo TODO">TODO</span> <span class="timestamp-wrapper"> <span class="timestamp">2014-03-26 Mi</span></span> Telephone conference on Testing: Verification and Validation level 2 kickoff</h3>
<div class="outline-text-3" id="text-2-4">

<p>26th of March starting at 11h00 to 12h30
Via gotomeeting <a href="https://global.gotomeeting.com/meeting/join/334291797">https://global.gotomeeting.com/meeting/join/334291797</a>
                Scrum Master for the second level VnV will be: Bernd Hekele
</p>
</div>

<div id="outline-container-2-4-1" class="outline-4">
<h4 id="sec-2-4-1"><span class="section-number-4">2.4.1</span> Details/ some topic:</h4>
<div class="outline-text-4" id="text-2-4-1">

<ol>
<li><code>[&nbsp;]</code> How to organize the backlog?
</li>
<li><code>[&nbsp;]</code> How to set up concurrent verification. 
<ul>
<li><code>[&nbsp;]</code> Provide verification for WP3: Check what WP3 modeled and provide test models.
</li>
<li><code>[&nbsp;]</code> How to reach a close coupling of modeling and verification and validation?
</li>
<li><code>[&nbsp;]</code> Does the Papyrus Model fit the modelling rules?
</li>
<li><code>[&nbsp;]</code> Are the names unique?
</li>
<li><code>[&nbsp;]</code> How to come to an easy way to conform to the modelling rules?
</li>
</ul>

</li>
<li><code>[&nbsp;]</code> Collect constraints on models.
</li>
<li><code>[&nbsp;]</code> Linking the requirements that can be verified.
</li>
<li><code>[&nbsp;]</code> Which part of the openETCS tool chain is usable for verification purposes?
</li>
<li><code>[&nbsp;]</code> Provide as soon as possible usable verification models to WP3.
</li>
</ol>

</div>

</div>

<div id="outline-container-2-4-2" class="outline-4">
<h4 id="sec-2-4-2"><span class="section-number-4">2.4.2</span> 3 Level of Verification</h4>
<div class="outline-text-4" id="text-2-4-2">

<ol>
<li>Level: Key Concepts
<ul>
<li>Focus on tool completing the process on existing tools
</li>
</ul>

</li>
<li>Level: Refinement of concepts, design and implementation
</li>
<li>Level: optimization and deployment
<ul>
<li>Optimization of existing verification and validation ways
</li>
<li>Focus on documentation and reuse-ability
</li>
</ul>

</li>
</ol>


</div>

</div>

<div id="outline-container-2-4-3" class="outline-4">
<h4 id="sec-2-4-3"><span class="section-number-4">2.4.3</span> Different Tasks:</h4>
<div class="outline-text-4" id="text-2-4-3">

<ul>
<li id="sec-2-4-3-1">Strategy Work/ Standardization:<br/>
<ul>
<li id="sec-2-4-3-1-1">create Use Cases<br/>
<ul>
<li><code>[&nbsp;]</code> write black box use case scenario
<ul>
<li>in bigger parts will be defined by Subset-076
</li>
</ul>

</li>
<li><code>[&nbsp;]</code> write white box use case scenario
<ul>
<li>new within openETCS
</li>
</ul>

</li>
<li><code>[&nbsp;]</code> write use cases for every repetitive task within VnV
</li>
</ul>

</li>
</ul>
<ul>
<li id="sec-2-4-3-1-2">write documentation<br/>
<ul>
<li><code>[&nbsp;]</code> write processes
<ul>
<li><code>[&nbsp;]</code> Artifact Description
<ul>
<li>a template and checklist for every type of artifact
</li>
<li>guidance for completing the artifacts
</li>
<li>checklist to ensure the quality of the artifact
</li>
</ul>

</li>
<li><code>[&nbsp;]</code> other documentation to enable collaboration
</li>
</ul>

</li>
</ul>

</li>
</ul>
<ul>
<li id="sec-2-4-3-1-3">write interface specifications (openETCS intern)<br/>
<ul>
<li><code>[&nbsp;]</code> Test Specification Format
<ul>
<li><code>[&nbsp;]</code> Syntax
</li>
<li><code>[&nbsp;]</code> Semantics
</li>
<li><code>[&nbsp;]</code> Rules of good use
</li>
</ul>

</li>
<li><code>[&nbsp;]</code> Exchange of DMI format
</li>
<li><code>[&nbsp;]</code> Exchange of laboratory interface format (Uni-Bremen &amp; DLR)
</li>
</ul>

</li>
</ul>
<ul>
<li id="sec-2-4-3-1-4">write verification for transformations<br/>
<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
<colgroup><col class="left" /><col class="left" /><col class="left" /><col class="left" /><col class="left" /><col class="left" /><col class="left" /><col class="left" />
</colgroup>
<thead>
<tr><th scope="col" class="left">from \ to</th><th scope="col" class="left">SysML</th><th scope="col" class="left">System- Scade</th><th scope="col" class="left">B</th><th scope="col" class="left">Petri-Nets</th><th scope="col" class="left">Scade</th><th scope="col" class="left">C-Code</th><th scope="col" class="left">System-C</th></tr>
</thead>
<tbody>
<tr><td class="left">SysML</td><td class="left">-</td><td class="left"><sup><a class="footref" name="fnr-.1" href="#fn-.1">1</a></sup></td><td class="left">Alexander Stante</td><td class="left"><sup><a class="footref" name="fnr-.2" href="#fn-.2">2</a></sup> Laas</td><td class="left">via System-Scade</td><td class="left">Jan Peleska</td><td class="left">Alexander nitsch <sup><a class="footref" name="fnr-.3" href="#fn-.3">3</a></sup></td></tr>
</tbody>
<tbody>
<tr><td class="left">System-Scade</td><td class="left"><sup><a class="footref" name="fnr-.4" href="#fn-.4">4</a></sup></td><td class="left">-</td><td class="left"></td><td class="left"></td><td class="left"><sup><a class="footref" name="fnr-.5" href="#fn-.5">5</a></sup></td><td class="left"></td><td class="left"></td></tr>
</tbody>
<tbody>
<tr><td class="left">B</td><td class="left"><sup><a class="footref" name="fnr-.6" href="#fn-.6">6</a></sup></td><td class="left"></td><td class="left">-</td><td class="left"></td><td class="left"></td><td class="left">provided by ClearSy</td><td class="left"></td></tr>
</tbody>
<tbody>
<tr><td class="left">Petri-Nets</td><td class="left">?</td><td class="left"></td><td class="left"></td><td class="left">-</td><td class="left"></td><td class="left"></td><td class="left"></td></tr>
</tbody>
<tbody>
<tr><td class="left">Scade</td><td class="left">via System Scade</td><td class="left"><sup><a class="footref" name="fnr-.7" href="#fn-.7">7</a></sup></td><td class="left"></td><td class="left">Christian Stahl <sup><a class="footref" name="fnr-.8" href="#fn-.8">8</a></sup></td><td class="left">-</td><td class="left">inside</td><td class="left">evaluation pending by URO</td></tr>
</tbody>
<tbody>
<tr><td class="left">C-Code</td><td class="left">?</td><td class="left"></td><td class="left"></td><td class="left"></td><td class="left"></td><td class="left">-</td><td class="left"></td></tr>
</tbody>
<tbody>
<tr><td class="left">System-C</td><td class="left">?</td><td class="left"></td><td class="left"></td><td class="left"></td><td class="left"></td><td class="left">already C++</td><td class="left">-</td></tr>
</tbody>
</table>

<div id="footnotes">
<h2 class="footnotes">Footnotes: </h2>
<div id="text-footnotes">
<p class="footnote"><sup><a class="footnum" name="fn-.4" href="#fnr-.4">4</a></sup> Already existing but additional files appear here 
</p>
<p class="footnote"><sup><a class="footnum" name="fn-.1" href="#fnr-.1">1</a></sup> Here the consistency checks are needed within the Eclipse ValidationFramework
</p>
<p class="footnote"><sup><a class="footnum" name="fn-.5" href="#fnr-.5">5</a></sup> Already existing and provided by ESTEREL 
</p>
<p class="footnote"><sup><a class="footnum" name="fn-.3" href="#fnr-.3">3</a></sup> via Acceleo
</p>
<p class="footnote"><sup><a class="footnum" name="fn-.6" href="#fnr-.6">6</a></sup> Alexander Stante: Would be an additional task
</p>
<p class="footnote"><sup><a class="footnum" name="fn-.8" href="#fnr-.8">8</a></sup> Behavioral properties: Only message flows are considered and transform SCADE (lustre) to petri nets using abstraction techniques
</p>
<p class="footnote"><sup><a class="footnum" name="fn-.7" href="#fnr-.7">7</a></sup> Back propagation is planned to be released by ESTEREL
</p>
<p class="footnote"><sup><a class="footnum" name="fn-.2" href="#fnr-.2">2</a></sup> Reduced scope of behavioral model
</p><ul>
<li><code>[&nbsp;]</code> write consistency checks on artifact itself
<ul>
<li><code>[&nbsp;]</code> update Verification and Validation Plan
</li>
</ul>

</li>
</ul>

</li>
</ul>
</li>
</ul>
<ul>
<li id="sec-2-4-3-2">Verification Work:<br/>
<ul>
<li><code>[&nbsp;]</code> Requirement Analysis
</li>
<li><code>[&nbsp;]</code> System Analysis
</li>
<li><code>[&nbsp;]</code> Testing
<ul>
<li><code>[&nbsp;]</code> write Test Specification
</li>
<li><code>[&nbsp;]</code> execute Test Specification
</li>
<li><code>[&nbsp;]</code> evaluate executed tests
</li>
</ul>

</li>
<li><code>[&nbsp;]</code> Behavioral testing done on SysML or SCADE level?
<ul>
<li>How to trace the results of the verification fomr SysML to scade
<ul>
<li>Scade does model checking on c-code and shows error on model level @Christian Stahl @Marc
</li>
</ul>

</li>
<li><code>[&nbsp;]</code> Update/ revive the Tools Artifacts Matrix @Jan @Marc
</li>
</ul>

</li>
<li><code>[&nbsp;]</code> Verify Artifacts by manual means
<ul>
<li><code>[&nbsp;]</code> Conformity
</li>
<li><code>[&nbsp;]</code> Assessment on Conformity
</li>
<li><code>[&nbsp;]</code> Coverage
</li>
<li><code>[&nbsp;]</code> Assessment of Coverage
</li>
</ul>

</li>
<li><code>[&nbsp;]</code> Verify Artifacts by automatic means
</li>
<li><code>[&nbsp;]</code> System Acceptance
</li>
</ul>

</li>
</ul>
<ul>
<li id="sec-2-4-3-3">Reviews<br/>
<ul>
<li><code>[&nbsp;]</code> Schedule Review (Model Verification)
</li>
<li><code>[&nbsp;]</code> Architecture review (Model Verification)
</li>
<li><code>[&nbsp;]</code> Code review (Code verification)
</li>
<li><code>[&nbsp;]</code> Process review (Safety)
</li>
<li><code>[&nbsp;]</code> Risk review (safety)
</li>
<li><code>[&nbsp;]</code> Project Result Reviews (Internal Assessment)
</li>
</ul>

</li>
</ul>
<ul>
<li id="sec-2-4-3-4">Validation Work<br/>
<ul>
<li><code>[&nbsp;]</code> Working on the perimeter on the system
<ul>
<li><code>[&nbsp;]</code> National Rules
</li>
<li><code>[&nbsp;]</code> Where does the system end
<ul>
<li><code>[&nbsp;]</code> what can the rest of the world replaced with to the system
</li>
</ul>

</li>
</ul>

</li>
<li><code>[&nbsp;]</code> Preparing the demonstrator data
<ul>
<li><code>[&nbsp;]</code> Track description formalization
</li>
<li><code>[&nbsp;]</code> Formalization of a minimum set of national rules
</li>
</ul>

</li>
</ul>

</li>
</ul>
<ul>
<li id="sec-2-4-3-5">Safety Work<br/>
<ul>
<li>Identify safety and reliability requirements
</li>
<li>Write hazard and risk analysis
</li>
<li>Provide feedback to development
</li>
</ul>

</li>
</ul>
<ul>
<li id="sec-2-4-3-6">Assessment of VnV Results<br/>
<ul>
<li>In principle for valid VnV results there has to be at least a second opinion
</li>
<li>Assess Verification and Validation results (German: Fachprüfung)
</li>
<li>The Assessment of the results becomes part of the result 
</li>
</ul>

</li>
</ul>
</div>

</div>

<div id="outline-container-2-4-4" class="outline-4">
<h4 id="sec-2-4-4"><span class="section-number-4">2.4.4</span> Timeline</h4>
<div class="outline-text-4" id="text-2-4-4">

<ul>
<li id="sec-2-4-4-1">Deliverables<br/>
The Milestone will be a quality gate to D4.3.x
<ul>
<li id="sec-2-4-4-1-1">M4.3.1 Model Based Verification<br/>
         due Q3 2014
</li>
</ul>
<ul>
<li id="sec-2-4-4-1-2">M4.3.2 Code Based Verification<br/>
         due Q3 2014
</li>
</ul>
<ul>
<li id="sec-2-4-4-1-3">M4.3.3 HRA<br/>
         due Q3 2014
</li>
</ul>
<ul>
<li id="sec-2-4-4-1-4">M4.3.4 Internal Assessment<br/>
         due Q4 2014
</li>
</ul>
<ul>
<li id="sec-2-4-4-1-5">D4.3.x<br/>
         due 2015
</li>
</ul>
</li>
</ul>
</div>

</div>

<div id="outline-container-2-4-5" class="outline-4">
<h4 id="sec-2-4-5"><span class="section-number-4">2.4.5</span> Thank you</h4>
<div class="outline-text-4" id="text-2-4-5">

</div>
