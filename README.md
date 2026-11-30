# Interoperable Specifications Profile

The purpose of the *Interoperable Specification Profile*, or *INSPEC* in short, is to promote interoperability through reuse of classes, properties and concepts across specifications. By reuse we mean using the same identifiers and therefore share the formal definitions, not just names. The intention is to allow the information models of specifications to form a larger network of definitions that can act as a basis for interoperability, improved quality, quicker development time and a supportive community with a shared knowledge base.

The requirements of interoperable specification are expressed in the form of a profile, this means that the requirements are expressed as special uses / pattern of something existing rather than introducing something entirely new. Absolute requirements are expressed with MUST / MUST NOT, strong requirements with SHOULD / SHOULD NOT and finally MAY for weaker recommendations, see [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt) for a longer treatment.

The formal specification can be found at <http://w3id.org/inspec/specification>.

## Profile parts

1. [INSPEC in a nutshell](#inspec-in-a-nutshell)
2. [Background and motivation↗](docs/background.md)
3. [Conceptual design and definitions↗](docs/design.md)
4. [Rules for interoperable specifications↗](docs/rules.md) ⇐ (**the contents of the formal specification**)
5. [Application Profiles as SHACL-INSPEC↗](docs/ap.md)
6. [Extractors, e.g. for UML models↗](docs/extractors/) (not part of the formal specification)
7. [Bootstrapping specifications↗](docs/bootstrapping.md)
8. [Harvesting interoperable specifications↗](docs/harvesting.md)
9. [Example specification according to the profile↗](docs/example.md)
10. [Application profiles and subclassing↗](docs/subclassing.md)
11. [Using the same property for different purposes↗](docs/property-reuse.md)

## INSPEC in a nutshell

A specification has historically often been seen as a specification document containing a mixture of background, motivation and more formal descriptions. A more modern way of looking at a specification is that it is a package of resources, some targeted towards human consumption while others towards processing by machines.

At the core of most specification is an **information model** that describes how data is expressed. An information model can be described informally in a specification document but can also be expressed more formally using a modelling language such as UML, ER-diagrams, OWL or RDFS. The information model is often expressed in terms of **classes**, **properties** (attributes and relations) as well as **concepts**. In addition, there is nearly always a visualization, typically in the form of a UML class **diagram**.

A consequence of aiming for reuse of classes and properties is that they need to defined more loosely so they are flexible enough to be combined in different ways. For instance, the property `publisher` from the Dublin Core Metadata Initiative is described in a sufficient generic manner so it can be applied to both a `Text` and a `Dataset`. Consequently, there is a need to describe how they are combined in a specific setting, we refer to this as an **application profile**.

Taken together, the following resources will have special roles in an interoperable specification:

* **data vocabulary** a container for:
  * **classes** that describes the kind of entities that exists in the data
  * **properties** corresponding to attributes on or relations between classes
* **terminology** a container for:
  * **concepts** provides fixed values with predefined meaning to be used as values in the data
  * **concept collection** a set of concepts assembled for a specific purpose
* **application profile** provides a mechanism for describing how classes, properties and concepts are combined in a new setting
* **diagrams** provides visualizations of the information model

<img src="docs/pics/interoperable_specifications_simple.svg" width="800">

Note 1 - diagrams are mostly valuable as a help for humans for getting an overview not for specifying formal information (which is provided in the vocabulary, terminology and application profile).

Note 2 - an interoperable specification may contain more resources than those mentioned above but this profile does not proscribe how they should be understood or treated.

## Who this profile targets

The interoperable specification profile targets anyone who has the task of describing an information model and is either required to or sees an added value in reusing classes, properties and concepts when possible. An added value could be improved quality, quicker development time and/or a supportive community with a shared knowledge base to lean on. An example of a more demanding requirement is *"the result should be interoperable with existing initiatives"*. Sometimes such requirement are expressed in law.

## Delimitations

This profile does note take a stance on specific tools.

## Process for the development of the profile

The interoperable specification profile is being developed as part of the metadata working group within ENA, Swedish digital infrastructure.
The work is led by [Agency for Digital Government (Digg)](https://www.digg.se).

For more details, see the [separate page with planned meetings, slides, notes, reference group etc.](process/index.md).

### Releases

Minor releases do not go through the more thorough review process involving the full reference group.

Differences to the previous release are documented in the [Changelog](CHANGELOG.md). The latest release is reached at [w3id.org/inspec/specification](https://w3id.org/inspec/specification) while older releases remain reachable under `https://w3id.org/inspec/specification/<version>`, e.g. [1.0.0](https://w3id.org/inspec/specification/1.0.0).

## How to give feedback

* Create and comment on issues in [Github](https://github.com/diggsweden/interoperable-specifications)
* Create pull-requests for concrete changes
* Participate in the reference group meetings
* Send mail to [info@digg.se](mailto:info@digg.se) for other questions or to reach out to get involved

The `main` branch of this repository contains the latest working draft of the specification whereas `deploy` contains the latest released version. Please consult the working draft before creating a new issue and use the `main` branch as the target for any pull-request.

## References and acknowledgements

### Preceding investigation

INSPEC builds on a pre-study carried out by Digg on national support for information models, [Undersökning systemstöd för informationsmodeller](https://github.com/diggsweden/information-models-investigation) (in Swedish only). The pre-study covers what information models are, a current-state analysis of existing solutions, the needs of the Swedish base data domains, and the requirements derived from them.

### Initiatives that inspired the profile

We have drawn inspiration from the following initiatives, several of which were analysed in the pre-study:

* [Tietomallit](https://tietomallit.suomi.fi) - the Finnish Interoperability Platform's tool for data vocabularies and application profiles.
* [OSLO](https://data.vlaanderen.be) - Open Standards for Linking Organisations, the Flemish framework and toolchain for semantic specifications.
* [Felles datakatalog](https://data.norge.no) - the Norwegian national catalogue of data, concepts and information models.
* [EntryScape Models](https://entryscape.com) - a tool for managing terminologies, data vocabularies and application profiles.
* [Sveriges dataportal](https://www.dataportal.se) - the Swedish data portal, which publishes specifications and terminologies.
* [SEMIC](https://interoperable-europe.ec.europa.eu/collection/semic-support-centre) - in particular the [SEMIC style guide](https://semiceu.github.io/style-guide/1.0.0/) and the [Core Vocabularies handbook](https://semiceu.github.io/core-vocs-handbook/).

### Earlier work on application profiles

INSPEC stands on a long tradition of work on metadata interoperability and application profiles, in particular within the Dublin Core community:

* Rachel Heery and Manjula Patel, [Application profiles: mixing and matching metadata schemas](https://ariadne.hosting.lboro.ac.uk/issue/25/app-profiles), Ariadne issue 25, 2000 - introduced application profiles as schemas combining elements from one or more namespaces.
* [The Singapore Framework for Dublin Core Application Profiles](https://www.dublincore.org/specifications/dublin-core/singapore-framework/), DCMI, 2007 - treats an application profile as a package of documented resources.
* [Description Set Profiles](https://www.dublincore.org/specifications/dublin-core/dc-dsp/), DCMI, 2008 - a constraint language for Dublin Core Application Profiles.
* [DC Tabular Application Profiles (DCTAP)](https://github.com/dcmi/dctap), DCMI - a simple tabular format for application profiles.
* Mikael Nilsson, [From Interoperability to Harmonization in Metadata Standardization: Designing an Evolvable Framework for Metadata Harmonization](https://kth.diva-portal.org/smash/record.jsf?pid=diva2:369527), doctoral thesis, KTH, 2010 - argues that harmonization depends on shared semantics rather than syntax, carried between standards by portable vocabularies.
* Emmanuel Pietriga, Christian Bizer, David Karger and Ryan Lee, [Fresnel: A Browser-Independent Presentation Vocabulary for RDF](https://www.w3.org/2005/04/fresnel-info/), ISWC 2006 - a vocabulary for how RDF data should be presented.
* Matthias Palmér, Fredrik Enoksson, Mikael Nilsson and Ambjörn Naeve, [Annotation profiles: Configuring forms to edit RDF](https://dcpapers.dublincore.org/article/952108640), DC-2007 - separates what data to capture (graph patterns) from how to present it (form templates); the model lives on in [RDForms](https://rdforms.org).

### Standards the profile is based on

* [The Profiles Vocabulary (PROF)](https://www.w3.org/TR/dx-prof/) - W3C
* [Shapes Constraint Language (SHACL)](https://www.w3.org/TR/shacl/) - W3C
* [RDF Schema](https://www.w3.org/TR/rdf-schema/) - W3C
* [SKOS](https://www.w3.org/TR/skos-reference/) - W3C
* [Scalable Vector Graphics (SVG) 1.1](https://www.w3.org/TR/SVG11/) - W3C
* [DCMI Metadata Terms](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/) - Dublin Core Metadata Initiative
