# Rules for interoperable specifications

The rules for interoperable specifications are divided into seven parts. The first five apply to anyone creating or distributing an interoperable specification, the sixth applies when interoperable specification parts are extracted from other specification parts, and the last one applies mainly to actors harvesting interoperable specifications:

1. Rules for interoperable specifications - PROF-INSPEC - based on [[[DX-PROF]]]
2. Rules for data vocabularies - RDFS-INSPEC - based on [[[RDF-SCHEMA]]]
3. Rules for terminologies - SKOS-INSPEC - based on [[[SKOS-REFERENCE]]]
4. Rules for application profiles - SHACL-INSPEC - based on [[[SHACL]]]
5. Rules for diagrams - SVG-INSPEC - based on [[[SVG11]]]
6. Rules for extracting specification parts - EXTRACT-INSPEC
7. Rules for enriching the interoperable specifications - ENRICH-INSPEC

## Rules for interoperable specifications - PROF-INSPEC

<img src="pics/interoperable_specifications_overview.svg" width="800" alt="A UML-style class diagram. Interoperable specification is a kind of Specification, and has two subtypes: Foundational interoperable specification and Profile interoperable specification. An interoperable specification is composed of Specification parts, which can be a Data vocabulary, a Terminology, a Diagram, or an Application profile. A profile interoperable specification additionally aggregates an Application profile.">

For a specification to be considered a interoperable specification the following must apply:

><span id="prof1"></span> **Rule PROF-1:** The "interoperable specification resource" and its parts MUST have URIs and be described with PROF, the interoperable specification resource MUST be typed either as `prof:Profile` (superclass `dcterms:Standard` is implicit) or only as `dcterms:Standard`, and have a `dcterms:conformsTo` point to `inspec:PROF`

><span id="prof2"></span> **Rule PROF-2:** All specification parts MUST be indicated via the `prof:hasResource` property from the interoperable specification and be typed as `prof:ResourceDescriptor`. An interoperable specification part MAY be a data vocabulary, a terminology, an application profile or a diagram. Other parts may exist but have no prescribed meaning by PROF-INSPEC.

><span id="prof3"></span> **Rule PROF-3:** Each data vocabulary MUST be detected by `dcterms:conformsTo` pointing to `inspec:RDFS` and MUST be possible to interpret as RDFS-INSPEC.

><span id="prof4"></span> **Rule PROF-4:** Each terminology MUST be detected by `dcterms:conformsTo` pointing to `inspec:SKOS` and MUST be possible to interpret as SKOS-INSPEC.

><span id="prof5"></span> **Rule PROF-5:** Each application profile MUST be detected by `dcterms:conformsTo` pointing to `inspec:SHACL` and MUST be possible to interpret as SHACL-INSPEC

><span id="prof6"></span> **Rule PROF-6:** A diagram MUST be detected by `dcterms:conformsTo` property pointing to `inspec:SVG` and MUST follow SVG-INSPEC

><span id="prof7"></span> **Rule PROF-7:** A **foundational** interoperable specification MUST contain at least one data vocabulary or one terminology, MUST NOT contain an application profile and MUST be typed as `dcterms:Standard`

><span id="prof8"></span> **Rule PROF-8:** A **profile** interoperable specification MUST contain at least one application profile and MUST be typed as `prof:Profile`

><span id="prof9"></span> **Rule PROF-9:** A profile interoperable specification MUST list all data vocabularies and terminologies it **uses** in the application profile explicitly as interoperable specification parts

><span id="prof10"></span> **Rule PROF-10:** Interoperable specification parts that are **reused** (as opposed to **introduced**) SHOULD indicate that by referring to the interoperable specification where they where introduced via the `prof:isInheritedFrom` property

## Rules for data vocabularies - RDFS-INSPEC

RDFS-INSPEC builds on top of the RDF Schema specification by providing the following additional restrictions:

><span id="dv1"></span> **Rule DV-1:** A data vocabulary MUST be expressed in a single RDF Dataset.<sup><a href="#fn1" id="fn1_1">[1]</a></sup>

><span id="dv2"></span> **Rule DV-2:** There MUST be a single "data vocabulary resource" typed as `owl:Ontology` in the RDF Dataset

><span id="dv3"></span> **Rule DV-3:** All included classes and properties of the data vocabulary MUST point to the "data vocabulary resource" via the `rdfs:isDefinedBy` property

><span id="dv4"></span> **Rule DV-4:** All included classes and properties as well as the data vocabulary resource MUST have URIs

><span id="dv5"></span> **Rule DV-5:** Classes and properties from other vocabularies MAY be included in the RDF Dataset, e.g. when being pointed to via `rdfs:subClassOf` and `rdfs:subProperty`, but MUST NOT point to the same "data vocabulary resource" via the `rdfs:isDefinedBy` property

><span id="dv6"></span> **Rule DV-6:** The "data vocabulary resource" MUST be indicated via the `dcterms:subject` property from the "interoperable specification part" (introduced in Rule PROF-2).

## Rules for terminologies - SKOS-INSPEC

SKOS-INSPEC builds on top of the SKOS specification by providing the following additional restrictions:

><span id="te1"></span> **Rule TE-1:** A terminology MUST be expressed in a single RDF Dataset.<sup><a href="#fn1" id="fn1_2">[1]</a></sup>

><span id="te2"></span> **Rule TE-2:** There MUST be a single "terminology resource" with a URI typed as `skos:ConceptScheme` in the RDF Dataset

><span id="te3"></span> **Rule TE-3:** All concepts and collections in the terminology MUST point to the "terminology resource" via the `skos:inScheme` property

><span id="te4"></span> **Rule TE-4:** All concepts, collections as well as the terminology resource MUST have URIs

><span id="te5"></span> **Rule TE-5:** The "terminology resource" MUST be indicated via the `dcterms:subject` property from the "interoperable specification part" (introduced in Rule PROF-2).

## Rules for application profiles - SHACL-INSPEC

SHACL-INSPEC builds on top of the SHACL specification by providing additional restrictions. Since SHACL is a rich language the following rules does not cover all situations. For instance, the following rules does not indicate how to specify how to restrict to concepts from a specific terminology. For a more complete treatment see the [SHACL-INSPEC separate document](https://diggsweden.github.io/interoperable-specifications/docs/ap.html) for patterns on how to use the profile in various situations.

<img src="pics/application_profile_overview.svg" width="800" alt="A diagram of the structure of an Application Profile. The profile is identified by URIs and can be the source of variants or refinements. It contains two groups of shapes. Public Shapes must have Violation severity, are identified by URIs, must have a label, and can be the source of refinements or variants; they comprise Main Node Shapes (with a target declaration), Supportive Node Shapes (no target declaration), and Property Shapes. Private Shapes are often blank nodes used for advanced constraints and ordering of property shapes, and comprise Node Shapes and Property Shapes.">

><span id="ap1"></span> **Rule AP-1:** An application profile MUST be expressed in a single RDF Dataset<sup><a href="#fn2" id="fn2_1">[2]</a></sup>

><span id="ap2"></span> **Rule AP-2:** There MUST be a single "application profile resource" with a URI in the RDF Dataset AND it MUST be the same as the "interoperable specification resource" (introduced in Rule PROF-1)

><span id="ap3"></span> **Rule AP-3:** All property shapes with a severity of `sh:Violation` and with at least one constraint are considered **public** and they MUST have URIs. Use unique URIs for the shapes, avoid re-using the URI of the target class.<sup><a href="#fn3" id="fn3_1">[3]</a></sup>

><span id="ap4"></span> **Rule AP-4:** All node shapes with a severity of `sh:Violation` are considered **public** and MUST have URIs

><span id="ap5"></span> **Rule AP-5:** Public node shapes are considered **main** if they have a target declaration, otherwise they are considered **supportive**

><span id="ap6"></span> **Rule AP-6:** All public node shapes, as well as all property shapes pointed to from those, MUST provide a label and MAY also provide a definition and a usage note

><span id="ap7"></span> **Rule AP-7:** A property shape *B* MAY express that it **refines** a public property shape *A* via the `inspec:refines` property only if *B* has the same `sh:path` as *A*, and for every constraint that both *A* and *B* state, every value that *B* accepts is also accepted by *A*.<sup><a href="#fn4" id="fn4_1">[4]</a></sup> A property shape MUST NOT refine more than one property shape. Where *B* states no label, definition or usage note, it is considered to provide that of *A*.

><span id="ap8"></span> **Rule AP-8:** A property shape MAY express that it is a **variant** of a public property shape via the `inspec:variant` property. A property shape MUST NOT be a variant of more than one property shape.

><span id="ap9"></span> **Rule AP-9:** A node shape *B* MAY express that it **refines** one or more public node shapes via the `inspec:refines` property only if for every refined node shape *A* and every property shape *X* in *A* either *X* or a refinement *Y* of *X* is in *B*. If *X* refines a property shape *Z* and holds no constraints other than those of *Z*, then *Z* or a refinement of *Z* in *B* also counts for *X*. If *B* has no property shapes of its own, it is considered to have the property shapes of all the node shapes it refines. Where *B* states no label, definition or usage note, it is considered to provide those of all the node shapes it refines.

><span id="ap10"></span> **Rule AP-10:** A node shape *B* MAY express that it is a **variant** of one or more public node shapes via the `inspec:variant` property only if for every such node shape *A* and every property shape *X* in *A* either *X* or *Y* is in *B* where *Y* is a refinement or a variant of *X*.<sup><a href="#fn5" id="fn5_1">[5]</a></sup> If *X* refines a property shape *Z* and holds no constraints other than those of *Z*, then *Z* or a refinement or a variant of *Z* in *B* also counts for *X*.<sup><a href="#fn5" id="fn5_2">[5]</a></sup> For every *A*, at least one of the property shapes must be a variant and not a refinement.

><span id="ap11"></span> **Rule AP-11:** An application profile *B* MAY express that it is a **subprofile of** of an application profile *A* via the `inspec:refines` property only if for every node shape *X* in *A* there is a refined node shape *Y* in *B*.

><span id="ap12"></span> **Rule AP-12:** An application profile *B* MAY express that it is a **variant** of a application profile *A* via the `inspec:variant` property only if for every node shape *X* in *A* there is a variant or refined node shape *Y* in *B*, at least one of the node shapes must be a variant and not a refinement.

><span id="ap13"></span> **Rule AP-13:** All public shapes of the application profile MUST point to the "application profile resource" via the `rdfs:isDefinedBy` property

><span id="ap14"></span> **Rule AP-14:** Shapes used for refinement or for variants MAY reside in other RDF Datasets as long as the dataset is pointed to via `owl:imports` AND there is either a `inspec:refines` or a `inspec:variant` relation between the application profile resources.

><span id="ap15"></span> **Rule AP-15:** Shapes from other application profiles used for refinement or for variants MAY be included in the RDF Dataset but MUST NOT point to the same "application profile resource" via the `rdfs:isDefinedBy` property

## Rules for diagrams - SVG-INSPEC

SVG-INSPEC builds on top of SVG to provide a way to clarify whether objects in a diagram corresponds to an entity recognized in interoperable specifications, i.e. a class, a property, a node-shape, a property-shape, a concept, a terminology, or a concept collection. Also interoperable specifications or foundational specifications should be possible to indicate as well as diagrams and data vocabularies if they are included in the diagram. Note that there are no hard restrictions on the diagrammatic style used. Although it should be noted that it is good idea to choose a style that is well known like something akin to UML class diagrams.

><span id="svg1"></span> **Rule SVG-1:** An element corresponding to an INSPEC entity MUST have a href pointing to it's URI. If the element corresponds to two things, e.g. both a class and a node-shape, the URI of the dominant one should be used.

><span id="svg2"></span> **Rule SVG-2:** An element corresponding to an INSPEC entity MUST have a custom data attribute on the form `data-inspec-type="TYPE"` where TYPE is one of foundational, application-profile, diagram, data-vocabulary, class, property, node-shape, property-shape, concept, terminology and concept-collection. If the element corresponds to two things, e.g. both a class and a node-shape they can be listed both with a separating comma, the first should be considered dominant.

><span id="svg3"></span> **Rule SVG-3:** An element corresponding to an INSPEC entity MAY have an id on the form `id="d_EID"` where EID is the md5 sum<sup><a href="#fn6" id="fn6_1">[6]</a></sup> of the entity's URI.

><span id="svg4"></span> **Rule SVG-4:** An element with type node-shape or property-shape MAY have a custom data attribute on the form `data-inspec-public="true"` if it is public according to rule AP-3 or AP-4.

><span id="svg5"></span> **Rule SVG-5:** An element with type node-shape that is also public MAY have a custom data attribute on the form `data-inspec-weight="WEIGHT"` where WEIGHT is either "main" or "supportive" according to rule AP-5.

## Rules for extracting specification parts - EXTRACT-INSPEC

This set of rules describes how interoperable specification parts can be extracted from other specification parts, e.g. a UML model. Extraction is a preparatory step; the extracted parts are treated and validated like any other interoperable specification parts. A consumer is expected to declare which extraction conventions it supports.

><span id="extract1"></span> **Rule EXTRACT-1:** An *extraction convention* is a `dcterms:Standard`, defined outside this specification,<sup><a href="#fn7" id="fn7_1">[7]</a></sup> that describes how interoperable specification parts are extracted from an artifact and which conventions that artifact must follow. An *extraction source* is a specification part whose `dcterms:conformsTo` points to an extraction convention. The resource indicated via its `prof:hasArtifact` MUST follow that extraction convention.

><span id="extract2"></span> **Rule EXTRACT-2:** The extraction results MAY be added, by the publisher or a consumer, as new specification parts (introduced in Rule PROF-2), and MUST then point to the extraction source via `dcterms:source`.

><span id="extract3"></span> **Rule EXTRACT-3:** If a specification part has `dcterms:source` pointing to an extraction source, that extraction source SHOULD be treated as fully extracted and SHOULD NOT be extracted again.

><span id="extract4"></span> **Rule EXTRACT-4:** Rules PROF-3 to PROF-10 MUST NOT be evaluated for an interoperable specification before all its extraction sources have been extracted.<sup><a href="#fn8" id="fn8_1">[8]</a></sup>

## Rules for enriching the interoperable specifications - ENRICH-INSPEC

This set of rules aim to enrich the interoperable specification by analysing the contents of, and interaction between, the different interoperable specification parts in order to surface information which may be valuable for a webb of interoperable specifications. Rules ENRICH-1 to ENRICH-4 add to the "interoperable specification resource", while Rules ENRICH-5 and ENRICH-6 derive a further form of the application profile.

><span id="enrich1"></span> **Rule ENRICH-1:** Every public property or node shape MAY be pointed to from the "interoperable specification resource" (introduced in Rule PROF-1) via the `dcterms:hasPart` property.

><span id="enrich2"></span> **Rule ENRICH-2:** For a profile interoperable specification all classes and properties referred to via public shapes MAY be explicitly indicated from the "interoperable specification resource". The indication SHOULD use `inspec:reuses` if the referred resource is part of a **reused** specification part (see Rule PROF-10), otherwise `inspec:introduces` SHOULD be used.

><span id="enrich3"></span> **Rule ENRICH-3:** For a foundational interoperable specification all classes and properties defined by (see Rule DV-3) an **introduced** data vocabulary MAY be explicitly indicated from the "interoperable specification resource" using `inspec:introduces`.

><span id="enrich4"></span> **Rule ENRICH-4:** If a `inspec:refines` relation is present in the application profile resource the specification introducing the refined application MAY be indicated from the "interoperable specification resource" using `prof:isProfileOf`.

><span id="enrich5"></span> **Rule ENRICH-5:** The application profile MAY be enriched into *validating SHACL* by resolving its refinements. A shape that refines other shapes via `inspec:refines` gets every *characteristic* of the shapes it refines that it does not state itself. A characteristic is what a shape states about the nodes it applies to: which nodes they are (targets), what they must satisfy (constraints, with their severity) and how they are presented (non-validating characteristics such as a label). What it states about the shape itself, e.g. `rdfs:isDefinedBy`, `sh:deactivated`, `inspec:refines` and `inspec:variant`, is not a characteristic. A refined shape is resolved before the shapes that refine it. `inspec:refines` is kept. Enriching validating SHACL MUST NOT change it.

><span id="enrich6"></span> **Rule ENRICH-6:** A characteristic is given by its main parameter, and a parameter that qualifies another belongs to its characteristic. All targets are one characteristic, as are a text in all its languages and the property shapes of a node shape. An `sh:or` whose members each only state a datatype is the same characteristic as `sh:datatype`, and likewise for classes; any other `sh:or` is a characteristic of its own.<sup><a href="#fn9" id="fn9_1">[9]</a></sup>

<section id="footnotes" style="font-size:smaller;border-top:1px solid" class="informative">
<ol>
 <li id="fn1">Both RDFS and SKOS introduce building blocks (classes and properties) for defining things (other classes, properties, concepts, collections) in an open world manner. However, both vocabularies and terminologies needs to work in the context of semantic specifications where it is stated explicitly what is included, hence it corresponds to a closed world perspective. Hence, in both RDFS-INSPEC and SKOS-INSPEC there is a restriction to assume that everything needed is provided in the indicated RDF Datasets. <a href="#fn1_1">↩<sup>1</sup></a><a href="#fn1_2">↩<sup>2</sup></a></li>
 <li id="fn2">SHACL supports imports declared via `owl:imports`, the rules are written from the perspective that these are respected and all RDF Datasets (potentially recursively) are imported first into a single RDF Dataset. <a href="#fn2_1">↩</a></li>
 <li id="fn3">Using implicit class targets makes it harder to re-use and extend the shape. It is therefore recommended to rather use an explicit `sh:targetClass` statement. <a href="#fn3_1">↩</a></li>
 <li id="fn4">How each constraint is compared is described in the <a href="https://diggsweden.github.io/interoperable-specifications/docs/ap.html#property_refinement">SHACL-INSPEC document</a>. <a href="#fn4_1">↩</a></li>
 <li id="fn5">A variant of a refinement of a property shape, and a refinement of a variant of it, also count as a variant of that property shape. <a href="#fn5_1">↩<sup>1</sup></a><a href="#fn5_2">↩<sup>2</sup></a></li>
 <li id="fn6">The id value could in principle be the URI, however, it is highly likely that we want to write CSS rules targeting individual elements and then we need to be more restrictive as CSS rules cannot use URIs as part of selectors. <a href="#fn6_1">↩</a></li>
 <li id="fn7">Extraction conventions maintained alongside INSPEC, such as the INSPEC UML extraction convention, are listed at <a href="https://w3id.org/inspec/extractors">https://w3id.org/inspec/extractors</a>. The list is not exhaustive and is not part of this specification. <a href="#fn7_1">↩</a></li>
 <li id="fn8">A consumer that does not support an extraction convention cannot establish conformance to PROF-INSPEC for specifications that depend on it. <a href="#fn8_1">↩</a></li>
 <li id="fn9">For example, `sh:flags` qualifies `sh:pattern`, and a node shape without property shapes of its own gets those of every node shape it refines. The details and edge cases are described in the <a href="https://diggsweden.github.io/interoperable-specifications/docs/ap.html#resolving_refinements">SHACL-INSPEC document</a>. <a href="#fn9_1">↩</a></li>
</ol>
</section>
