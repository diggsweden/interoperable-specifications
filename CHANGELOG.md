# Changelog

All notable changes to the INSPEC (Interoperable Specifications Profile)
specification are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Each version groups its entries into three sections that are always present,
even when empty: **Specification rules (`rules.md`)**, **Vocabulary
(`datavoc/`)**, and **Other changes**.

The formal specification is published at <http://w3id.org/inspec/specification>.

## [1.1.2-dev] - Unreleased

### Specification rules (`rules.md`)

#### Added

- New extraction rule set `EXTRACT-INSPEC` (`EXTRACT-1`–`EXTRACT-4`) for
  extracting interoperable specification parts from other specification parts,
  with a non-normative pointer to the extraction conventions maintained
  alongside INSPEC.
- New rules `ENRICH-5` and `ENRICH-6` for resolving refinements into
  validating SHACL: a shape that refines other shapes gets the characteristics
  of the refined shapes that it does not state itself.

#### Changed

- Clarified in `PROF-2` that other parts have no prescribed meaning by
  PROF-INSPEC, as other rule sets such as EXTRACT-INSPEC may give them one.
- Refinement via `inspec:refines` no longer uses `sh:and`, a refinement must
  not loosen the constraints of the shape it refines, and a node shape may
  refine several node shapes. Affects `AP-3`, `AP-7` and `AP-9`.
- A node shape may be a variant of several node shapes, with at least one
  variant property shape for each, and a property shape of at most one.
  Affects `AP-8` and `AP-10`.
- A property shape of a refined node shape that holds no constraints other
  than those of the property shape it refines, such as a blank node that only
  renames or reorders it, is also covered by that property shape or a
  refinement or variant of it. Affects `AP-9` and `AP-10`.
- A shape that refines another and states no label, definition or usage note
  is considered to provide that of the shape it refines, so that it meets
  `AP-6` without repeating them. Affects `AP-7` and `AP-9`.
- Clarified that a variant of a refinement of a property shape, and a
  refinement of a variant of it, count as a variant of it. Affects `AP-10`.

### Vocabulary (`datavoc/`)

#### Added

- New extractors data vocabulary (`datavoc/extractors/`), separate from the
  core INSPEC vocabulary, with `inspec-uml:UML`, `inspec-uml:ontology`,
  `inspec-uml:ontologyDiagram`, `inspec-uml:apDiagram` and
  `inspec-uml:extractionOption` for describing a UML model from which
  interoperable specification parts are extracted, and the concept scheme
  `inspec-uml:ExtractionOptions` with the extraction options
  `inspec-uml:osloUris` and `inspec-uml:implicitOrder`.

#### Fixed

- Typed the profile standards (`inspec:PROF`, `inspec:RDFS`, `inspec:SKOS`,
  `inspec:SHACL`, `inspec:SVG`) as `dcterms:Standard` instead of using the
  undeclared `dct:` prefix, which made `vocabulary.ttl` invalid Turtle.

### Other changes

- Removed the `inspec:UML_OSLO` and `inspec:CSV` placeholders from the
  bootstrapping specifications, as extraction conventions are defined outside
  the core specification.
- Added an extractors landing page (`docs/extractors/`), linked from the
  README, listing the extraction conventions maintained alongside INSPEC.
- Added the INSPEC UML extraction convention (`docs/extractors/uml.md`).
- Described harvesting from UML models in the harvesting documentation.
- Recommended `rdfs:label` and `rdfs:comment` over `sh:name` and
  `sh:description` on node shapes in the application profile documentation,
  since SHACL 1.0 defines the latter for property shapes only. Either is
  allowed. Updated the example and the UML tag convention to match.
- Added examples of refining a node shape that refines a property shape in a
  blank node to the application profile documentation.
- Renamed the node shapes of the order example in the application profile
  documentation to `ex:ns-report` and `ex:ns-report2`, as they clashed with the
  book examples, and made `ex:ns-report2` declare that it refines
  `ex:ns-report`.
- Updated how constraints are compared for a refinement in the application
  profile documentation: `sh:hasValue` may add values, `sh:languageIn` and
  `sh:uniqueLang` are covered, and a severity other than those SHACL defines
  can only be verified when equal.
- Described in the application profile documentation that a qualifying
  parameter the refined shape states without its main parameter, such as
  `sh:flags` without `sh:pattern`, is not copied when refinements are
  resolved.

## [1.1.1] - 2026-09-22

### Specification rules (`rules.md`)

#### Changed

- Clarified `ENRICH-2` to cover only classes and properties referred to via
  **public** shapes, aligning it with `ENRICH-1` and `AP-13`.

### Vocabulary (`datavoc/`)

### Other changes

- Updated the harvesting documentation to reflect the `ENRICH-2` restriction to
  public shapes.
- Used `sh:hasValue` rather than `sh:in` for `rdf:type` in the examples, and
  exemplified main and supportive node shapes.
- Made minor corrections to the examples.
- Declared the document language (`lang="en"`) on the specification pages,
  including the archived copies, to meet WCAG 3.1.1 (Language of Page, level A).
- Documented the release process in the README: that minor releases skip the
  full reference group review, that differences are documented in the
  changelog, and that older releases remain reachable under
  `https://w3id.org/inspec/specification/<version>`.
- Set an explicit publish date for the archived 1.0.0 specification.

## [1.1.0] - 2026-06-16

### Specification rules (`rules.md`)

#### Added

- New enrichment rule set `ENRICH-INSPEC` (`ENRICH-1`–`ENRICH-4`) separating
  optional enrichment from the core rules:
  - `ENRICH-1` — `dcterms:hasPart` from the interoperable specification
    resource to public property/node shapes (previously part of `AP-3`/`AP-4`).
  - `ENRICH-2` — optional `inspec:reuses`/`inspec:introduces` indication of
    classes and properties for profile interoperable specifications (moved from
    the former `AP-16`).
  - `ENRICH-3` — complement to `ENRICH-2` for foundational interoperable
    specifications.
  - `ENRICH-4` — how `prof:isProfileOf` can be inferred from an
    `inspec:refines` relation in the application profile.
- Rules `AP-13` and `AP-15` mandating use of `rdfs:isDefinedBy` to link shapes
  to the application profile resource.

#### Changed

- Relabelled the `INSPEC-#` rules as `PROF-#`.
- `inspec:refines` is now also used between application profile resources,
  replacing the previous `prof:isProfileOf` recommendation; `prof:isProfileOf`
  is left unchanged from the Profiles vocabulary.
- Relaxed `AP-3` and `AP-4`: setting `dcterms:hasPart` is no longer required;
  this is now described as part of the harvesting process (see `ENRICH-1`).
- Clarified `PROF-1` that the `prof:Profile` / `dcterms:Standard` typing is an
  exclusive choice.
- Added a note to `AP-3` discouraging implicit class targets.

#### Fixed

- Fixed capitalisation of `sh:Severity` instances and of "MAY BE" (only "MAY"
  is a keyword).

### Vocabulary (`datavoc/`)

#### Changed

- Extended the range and domain of `inspec:refines` to support its use between
  application profile resources.
- Relabelled the `INSPEC-#` rule references as `PROF-#`.
- Dropped rule numbering from the vocabulary terms.

### Other changes

- Dropped rule numbering from the bootstrapping document.
- Corrected the namespace for `profrole` in the examples.
- Fixed `dcterms:hasPart` references to property shapes in the examples.
- Updated the examples and harvesting documentation to reflect the rule and
  vocabulary changes.
- Made `main` the working draft and `deploy` the deployed/released branch.
- Archive specification under e.g. `docs/1.0.0/` to keep older versions available.
- Add a CHANGELOG.

## [1.0.0] - 2025-11-28

Initial released version of the INSPEC specification, defining profiles of:

- PROF (W3C Profiles Vocabulary) — for specification structure.
- RDFS — for data vocabularies.
- SKOS — for terminologies.
- SHACL — for application profiles.
- SVG — for diagrams.

[1.1.2-dev]: https://github.com/diggsweden/interoperable-specifications/compare/v1.1.1...main
[1.1.1]: https://github.com/diggsweden/interoperable-specifications/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/diggsweden/interoperable-specifications/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/diggsweden/interoperable-specifications/releases/tag/v1.0.0
