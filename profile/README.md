<p align="center">
  <img src="img/ehds-integration-hub.png" alt="EHDS Integration Hub: five layers of the European Health Data Space in one knowledge graph" width="820">
</p>

# EHDS Integration Hub

Open-source reference implementations for the
[European Health Data Space](https://eur-lex.europa.eu/eli/reg/2025/327/oj/eng)
(Regulation (EU) 2025/327): how health data is shared between data holders, health data
access bodies and researchers (secondary use), and how a patient holds and shares their own
record (primary use). Everything here runs on synthetic data and fictional organisations.

## Projects

| | Project | What it is |
| --- | --- | --- |
| <img src="img/logo.png" width="48" alt=""> | **[EHDS Integration Hub](https://github.com/EHDS-Integration-Hub/MinimumViableHealthDataspacev2)** | A health dataspace on [Eclipse Dataspace Components](https://github.com/eclipse-edc): the Dataspace Protocol 2025-1, the Decentralized Claims Protocol 1.0, HL7 FHIR R4, OMOP CDM 5.4 and HealthDCAT-AP in one Neo4j knowledge graph, with data permits, a secure processing environment on confidential containers and k-anonymous results. [Docs](https://ma3u.github.io/MinimumViableHealthDataspacev2/docs) · [Live demo](https://ehds.mabu.red) |
| <img src="img/klarbefund-icon.png" width="48" alt=""> | **[Klarbefund](https://github.com/EHDS-Integration-Hub/relate-hackathon-team)** | Patient-held health data: paper lab reports and Apple Watch values, coded with LOINC, in one encrypted graph on the person's own iPhone and Mac. No cloud; an assistant reads it read-only over MCP. [Website](https://klarbefund.mabu.red/) · [Slides](https://klarbefund.mabu.red/slides.html) |

<p align="center">
  <img src="img/ehds-layers.png" alt="The five layers: data access and governance, metadata catalogue, clinical data, research data, terminologies" width="820">
</p>

<p align="center">
  <a href="https://klarbefund.mabu.red/slides.html"><img src="img/klarbefund-cover.png" alt="Klarbefund: my local health graph, not the cloud's" width="620"></a>
</p>

## Standards

[Dataspace Protocol 2025-1](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/) ·
[Decentralized Claims Protocol 1.0](https://projects.eclipse.org/projects/technology.dataspace-dcp) ·
[HL7 FHIR R4](https://hl7.org/fhir/R4/) and the [EEHRxF](https://hl7.eu/fhir/) profiles ·
[OMOP CDM 5.4](https://ohdsi.github.io/CommonDataModel/) ·
[HealthDCAT-AP](https://healthdataeu.pages.code.europa.eu/healthdcat-ap/) ·
[ODRL 2.2](https://www.w3.org/TR/odrl-model/) ·
[LOINC](https://loinc.org/), SNOMED CT, ICD-10

## Get involved

- Questions and ideas: the Discussions of each repository.
- Bugs: the issue templates of each repository.
- Security: report privately, see [SECURITY.md](https://github.com/EHDS-Integration-Hub/.github/blob/main/SECURITY.md).
- Contributing: [CONTRIBUTING.md](https://github.com/EHDS-Integration-Hub/.github/blob/main/CONTRIBUTING.md).

All projects are licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
