<p align="center">
  <img src="img/health-integration-hub.png" alt="Health Integration Hub: the latest health data standards in action, and testable together" width="820">
</p>

# Health Integration Hub

Open-source reference implementations that show the latest health data standards working
**together**, and integration tests that prove it. For anyone who builds, buys or regulates
health data infrastructure, anywhere: hospitals and vendors, research networks, health data
access bodies, patients' apps. Everything runs on synthetic data and fictional organisations.

## What we cover

| Area | Standards | Status |
| --- | --- | --- |
| **Exchange** | [HL7 FHIR R4](https://hl7.org/fhir/R4/), the [EEHRxF](https://hl7.eu/fhir/) profiles | in use |
| | [openEHR](https://www.openehr.org/), reached through the same dataspace connectors | planned |
| | HL7 FHIR R5 | planned |
| **Catalogue** | [HealthDCAT-AP](https://healthdataeu.pages.code.europa.eu/healthdcat-ap/), DCAT-AP 3 | in use |
| **Research** | [OMOP CDM 5.4](https://ohdsi.github.io/CommonDataModel/), cohorts with k-anonymous results | in use |
| **Terminologies** | SNOMED CT, LOINC, ICD-10 | in use |
| | ICD-11 | planned |
| **Analytics** | [Apache Iceberg](https://iceberg.apache.org/) tables for OMOP and FHIR views, the Iceberg REST catalog with [Apache Polaris](https://polaris.apache.org/), [SQL on FHIR v2](https://build.fhir.org/ig/FHIR/sql-on-fhir-v2) to Parquet | planned |
| | Unity Catalog and lakehouse platforms as test targets: the same synthetic cohort, the same answers | planned |
| **Dataspaces** | [Dataspace Protocol 2025-1](https://eclipse-dataspace-protocol-base.github.io/DataspaceProtocol/), [Decentralized Claims Protocol 1.0](https://projects.eclipse.org/projects/technology.dataspace-dcp), [ODRL 2.2](https://www.w3.org/TR/odrl-model/), on [Eclipse Dataspace Components](https://github.com/eclipse-edc) | in use |
| **Secure processing** | Secure processing environments as confidential containers with remote attestation (AMD SEV-SNP, the [Confidential Containers](https://confidentialcontainers.org/) Trustee), a federation of attested workspaces, k-anonymous results | in use |
| **Mobile and identity** | Patient apps on iOS, Android and Mac; sign-in with the [EU Digital Identity Wallet](https://ec.europa.eu/digital-building-blocks/sites/display/EUDIGITALIDENTITYWALLET/) (OpenID4VP); Apple App Attest for app accounts | in use |
| | Windows app | planned |
| **Regulation** | European Health Data Space, [Regulation (EU) 2025/327](https://eur-lex.europa.eu/eli/reg/2025/327/oj/eng): primary and secondary use | in use |

## Projects

<img src="img/logo.png" width="120" height="120" align="left" alt="EHDS Integration Hub logo">

### [EHDS Integration Hub](https://github.com/ma3u/MinimumViableHealthDataspacev2)

The secondary-use side: data holders, health data access bodies and researchers on Eclipse
Dataspace Components, with FHIR, OMOP, HealthDCAT-AP and the terminologies in one Neo4j
knowledge graph, data permits, a secure processing environment on confidential containers,
and conformance runs against the Eclipse Dataspace TCK.
[Docs](https://ma3u.github.io/MinimumViableHealthDataspacev2/docs) · [Live demo](https://ehds.mabu.red)

<br clear="left">

<img src="img/klarbefund-icon.png" width="120" height="120" align="left" alt="Klarbefund app icon">

### [Klarbefund](https://github.com/ma3u/relate-hackathon-team)

The primary-use side: paper lab reports and Apple Watch values, coded with LOINC, in one
encrypted graph on the person's own iPhone and Mac. No cloud; an assistant reads it read-only
over MCP. [Website](https://klarbefund.mabu.red/) · [Slides](https://klarbefund.mabu.red/slides.html)

<br clear="left">

<p align="center">
  <a href="https://klarbefund.mabu.red/slides.html"><img src="img/klarbefund-cover.png" alt="Klarbefund: my local health graph, not the cloud's" width="620"></a>
</p>

## Integration tests

Every standard comes with tests that run against the real thing: protocol conformance
(Dataspace TCK, DCP TCK), FHIR and OMOP checks, catalogue validation, end-to-end journeys
per role, and an API collection a partner can run against their own stack.
Bring your system and test it against ours.

## Get involved

- Questions, ideas and "can it do X": [Discussions](https://github.com/orgs/Health-Integration-Hub/discussions).
- What is planned: the [Roadmap](https://github.com/orgs/Health-Integration-Hub/projects/1).
- Bugs: the issue templates of each repository.
- Security: report privately, see [SECURITY.md](https://github.com/Health-Integration-Hub/.github/blob/main/SECURITY.md).
- Contributing: [CONTRIBUTING.md](https://github.com/Health-Integration-Hub/.github/blob/main/CONTRIBUTING.md).

All projects are licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
