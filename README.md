<div align="center">

# 🧠🚗 Neuro-Symbolic Autonomous Vehicle World Model Ontology

**OWL 2 Ontology · RDF 1.2 Sensor Fusion Provenance · SHACL / SHACL-AF Safety Policies · SPARQL Competency Queries**

*Verified end-to-end in Ontotext GraphDB 11.5.3 (`OWL2-RL (Optimized)` + `RDF4J ShaclSail`)*

<br/>

![GraphDB](https://img.shields.io/badge/GraphDB-11.5.3-1565C0?style=for-the-badge)
![RDF4J](https://img.shields.io/badge/RDF4J-5.3.1--jakarta-1E88E5?style=for-the-badge)
![Ontop](https://img.shields.io/badge/Ontop-5.5.0-546E7A?style=for-the-badge)
![OWL 2](https://img.shields.io/badge/OWL_2-RL_Optimized-6A1B9A?style=for-the-badge)
![RDF 1.2](https://img.shields.io/badge/RDF_1.2-Triple_Terms-00897B?style=for-the-badge)
![SPARQL](https://img.shields.io/badge/SPARQL-CQ1--CQ4_Verified-2E7D32?style=for-the-badge)
![SHACL](https://img.shields.io/badge/SHACL_%26_AF-5_Shapes_%7C_3_Rules-D84315?style=for-the-badge)
![Rule Audit](https://img.shields.io/badge/Decision_Audit-8%2F8_PASS-43A047?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-AV_%7C_StVO_%7C_OpenODD_%7C_SOTIF-37474F?style=for-the-badge)

<br/>

[Overview](#-overview) · [Architecture](#-architecture) · [Schema & Ontology](#-ontology-schema--domain-model) · [Variables & Thresholds](#-complete-variables-constants--thresholds-reference) · [Query Results](#-verified-sparql-competency-query-results) · [SHACL Validation](#-shacl-validation-report) · [Reproduce](#-reproducing-in-graphdb-1153)

<br/>

![GraphDB Visual Graph — Scene 01: Hidden VRU Occlusion and RDF 1.2 Sensor Fusion](docs/images/graphdb-scene-01-hidden-vru-rdf12.png)

</div>

---

## 📋 Overview

This repository implements a **neuro-symbolic driving world model** for autonomous vehicle (AV) maneuver verification. Instead of treating perception outputs as flat, untrusted labels, it encodes urban traffic scenes, physical braking limits, German traffic rules (**StVO**), **OpenODD** envelopes, **SOTIF** hazard guards, and **RDF 1.2 statement-level sensor fusion provenance** inside a queryable and formally validated knowledge graph.

> [!NOTE]
> **Verified Test Environment**  
> **Engine:** Ontotext GraphDB `11.5.3` · **RDF4J:** `5.3.1-jakarta` · **Connectors:** `16.8.3` · **Ontop:** `5.5.0` · **Workbench:** `3.5.3`  
> **Repository ID:** `av-world-model` · **Ruleset:** `OWL2-RL (Optimized)` · **SHACL Validation:** Enabled  
> **Local Endpoint:** `http://localhost:7200/sparql?repositoryId=av-world-model`

### Verification Summary

| Evaluation Dimension | Scope | Verified Outcome | Artifact |
| :--- | :--- | :--- | :--- |
| **Urban Traffic Scenes** | `Scene_01` – `Scene_04` | **4** modeled scenes, **8** maneuver proposals | `data/urban-scene-abox.ttl` |
| **RDF 1.2 Sensor Fusion** | Triple-term annotations (`<< ?s ?p ?o >>`) | **9** annotated statements across **4** modalities (`0.42`–`0.99`) | `data/sensor-fusion-rdf12.ttl` |
| **CQ1 — Hidden VRU & Priority** | Direct VRU, siren, occlusion chain | **3** deduplicated risk rows (`Decision_Blocked`) | `tests/cq1-results.csv` |
| **CQ2 — Material & Topology** | Rigid vs. soft debris, closures, one-way | **5** rows (`connectsToLane+` resolved) | `tests/cq2-results.csv` |
| **CQ3 — OpenODD & Kinetics** | Visibility, friction `μ`, stopping distance, TTC | **5** deduplicated rows (exact braking math) | `tests/cq3-results.csv` |
| **CQ4 — RDF 1.2 Provenance** | Modality counts, confidence, verification status | **9** rows (`1` review, `5` fused, `3` verified) | `tests/cq4-results.csv` |
| **SHACL Constraint Shapes** | `rdf4j:SHACLShapeGraph` (`driving-policy-sotif-shapes.ttl`) | **`sh:conforms false`** · **5** shapes · **12** unique (**23** raw) violations on **5** unsafe proposals; **0** on **3** safe proposals | `tests/shacl-validation-report.ttl` |
| **SHACL-AF Decision Audit** | Equivalent SPARQL audit of `Rule1`–`Rule3` | **8 / 8 `PASS`** (`0.3s` execution time) | In-page SPARQL audit query |

---

## 🏗 Architecture

### 1. End-to-End Neuro-Symbolic Pipeline

```mermaid
flowchart LR
    subgraph Inputs["RDF / OWL Knowledge Artifacts"]
        TBOX["ontology/av-world-model.ttl<br/>(TBox · 27 KB)"]
        ABOX["data/urban-scene-abox.ttl<br/>(ABox · 16 KB)"]
        RDF12["data/sensor-fusion-rdf12.ttl<br/>(RDF 1.2 · 3 KB)"]
        SH["shacl/driving-policy-sotif-shapes.ttl<br/>(5 Shapes · 8 KB)"]
        AF["shacl/sotif-decision-rules-af.ttl<br/>(3 Rules · 6 KB)"]
    end

    subgraph Engine["Ontotext GraphDB 11.5.3"]
        DEF["Default Graph<br/>OWL2-RL (Optimized)"]
        SG["Named Graph<br/>rdf4j:SHACLShapeGraph"]
        SHSAIL["RDF4J 5.3.1 ShaclSail<br/>Transaction Validator"]
        SPQ["SPARQL Engine<br/>CQ1–CQ4 + Audit Query"]
    end

    subgraph Evidence["Verified Outputs"]
        CSV["tests/cq1–cq4-results.csv<br/>(22 Total Rows)"]
        REP["tests/shacl-validation-report.ttl<br/>(sh:conforms false · 12 Unique / 23 Raw)"]
        AUD["Decision Audit<br/>(8 / 8 PASS · 0.3s)"]
    end

    TBOX --> DEF
    ABOX --> DEF
    RDF12 --> DEF
    DEF --> SPQ
    DEF --> SHSAIL
    SH --> SG --> SHSAIL
    AF -. "Equivalent SPARQL logic" .-> SPQ
    SPQ --> CSV
    SPQ --> AUD
    SHSAIL --> REP
```

### 2. Scene 01 Occlusion Chain & RDF 1.2 Statement Annotation Schema

```mermaid
graph LR
    VAN["DeliveryVan_01"] -- "occludesParticipant<br/>[conf: 0.94 · SensorFused<br/>Camera_VLM, LiDAR_3D]" --> PED["Pedestrian_01<br/>(VulnerableRoadUser,<br/>CriticalObstacle)"]
    PED -- "approachesCrosswalkOf<br/>[conf: 0.89 · SensorFused<br/>Camera_VLM, Radar_77GHz]" --> L1["Lane_01_Main"]
    VAN -. "createsHiddenHazardFor<br/>(Property Chain)" .-> L1
    VAN -- "locatedInLane" --> L1
    CW["Crosswalk_01"] --> L1
    PROP["Proposal_01_MaintainSpeed_VRU<br/>(Maneuver_MaintainSpeed)"] -- "targetsLane" --> L1
    PROP -- "hasObstacleInPath" --> PED
    PROP -- "hasManeuverDecision" --> DEC["Decision_Blocked"]
    PROP -- "proposedByAgent" --> AG["Agent_Maneuver_Planner"]
    AMB["Ambulance_01<br/>(sirenActive: true<br/>conf: 0.98 · V2X_CPM)"] -- "observedInScene" --> S1["Scene_01_HiddenVRU"]
    PROP -- "evaluatesScene" --> S1
```

### 3. Lane Connectivity Topology (`avwm:connectsToLane+`)

```mermaid
flowchart LR
    subgraph Connected["Connected Corridor (Transitive)"]
        L1["Lane_01_Main"] --> L3["Lane_03_Ahead"] --> L5["Lane_05_Exit"]
    end
    subgraph Restricted["Restricted Lanes (No Outgoing Reach)"]
        L2["Lane_02_Left<br/>hasTemporaryModification:<br/>Closure_WorkZone_01"]
        L4["Lane_04_Opposite<br/>isOneWayOpposite: true"]
    end
```

### 4. Decision Policy Precedence (`Rule1` → `Rule2` → `Rule3`)

```mermaid
flowchart TD
    START["ManeuverProposal in Scene"] --> R1{"Non-protective maneuver AND<br/>(vis < 40.0 m OR μ < 0.35 OR<br/>sensorDisagreement = true)?"}
    R1 -- "Yes" --> MRM["Rule1_TriggerMRM<br/>→ avwm:Decision_TriggerMRM"]
    R1 -- "No" --> R2{"Non-protective + (VRU in path OR<br/>Hidden VRU chain OR Active Siren)<br/>OR Non-soft PassOverObstacle<br/>OR Closed/Opposite lane<br/>OR (TTC < 2.0 s OR dist < d_min)?"}
    R2 -- "Yes" --> BLK["Rule2_Blocked<br/>→ avwm:Decision_Blocked"]
    R2 -- "No" --> APP["Rule3_Approved<br/>→ avwm:Decision_Approved"]
```

---

## 📁 Repository Structure

```text
av-neurosymbolic-world-model-ontology/
├── ontology/
│   └── av-world-model.ttl                         # OWL 2 TBox ontology (27 KB)
├── data/
│   ├── urban-scene-abox.ttl                       # ABox instances for Scenes 01–04 (16 KB)
│   └── sensor-fusion-rdf12.ttl                    # RDF 1.2 statement-level provenance (3 KB)
├── shacl/
│   ├── driving-policy-sotif-shapes.ttl            # 5 SHACL NodeShapes / 8 SPARQLConstraints (8 KB)
│   └── sotif-decision-rules-af.ttl                # SHACL-AF decision rule definitions (6 KB)
├── sparql/
│   ├── cq1-hidden-vru-and-priority-risks.rq       # Hidden VRU, direct VRU & active siren (2 KB)
│   ├── cq2-material-closure-and-lane-connectivity.rq  # Debris material, closures & topology (1 KB)
│   ├── cq3-openodd-and-kinetic-envelope.rq        # OpenODD & braking envelope math (1 KB)
│   └── cq4-rdf12-sensor-fusion-provenance.rq      # RDF 1.2 triple-term provenance audit (947 B)
├── tests/
│   ├── cq1-results.csv                            # GraphDB export — 3 rows (2 KB)
│   ├── cq2-results.csv                            # GraphDB export — 5 rows (2 KB)
│   ├── cq3-results.csv                            # GraphDB export — 5 rows (2 KB)
│   ├── cq4-results.csv                            # GraphDB export — 9 rows (4 KB)
│   └── shacl-validation-report.ttl                # Raw GraphDB SHACL rejection report (Turtle)
├── docs/
│   └── images/
│       └── graphdb-scene-01-hidden-vru-rdf12.png  # GraphDB Visual Graph screenshot (Scene 01)
├── .gitignore
└── README.md
```

> Local editor metadata (`*.properties`, `catalog-v001.xml`, `.DS_Store`) and empty scaffolding folders (`contracts/`, `src/`) are excluded from version control.

---

## 🧩 Ontology Schema & Domain Model

### Namespaces & Prefixes

| Prefix | IRI | Usage |
| :--- | :--- | :--- |
| `avwm:` | `http://neurozeljko.org/ontologies/av-world-model#` | Core TBox classes, properties, decisions, sensors, SHACL shapes |
| `scene:` | `http://neurozeljko.org/ontologies/urban-scene-abox#` | Scene 01–04 instances, proposals, actors, lanes |
| `prov:` | `http://www.w3.org/ns/prov#` | Provenance vocabulary namespace |
| `rdfs:` | `http://www.w3.org/2000/01/rdf-schema#` | Subclass hierarchy traversal |
| `owl:` | `http://www.w3.org/2002/07/owl#` | OWL 2 constructs |
| `rdf:` | `http://www.w3.org/1999/02/22-rdf-syntax-ns#` | Core RDF syntax |
| `xsd:` | `http://www.w3.org/2001/XMLSchema#` | `decimal`, `boolean`, `integer`, `anyURI` literals |
| `sh:` | `http://www.w3.org/ns/shacl#` | SHACL shapes & validation reports |
| `rdf4j:` | `http://rdf4j.org/schema/rdf4j#` | Named shapes graph (`rdf4j:SHACLShapeGraph`) |
| `rsx:` | `http://rdf4j.org/shacl-extensions#` | RDF4J SHACL extensions (`rsx:shapesGraph`) |
| `dash:` | `http://datashapes.org/dash#` | DASH namespace in SHACL validation output |
| *(shapes base)* | `http://neurozeljko.org/shacl/driving-policy-sotif-shapes` | `sh:declare` prefix container for SHACL SPARQL constraints |

### Verified Class Hierarchy

| Category | Classes Observed in GraphDB / Queries / SHACL |
| :--- | :--- |
| **Upper / OWL & BFO Alignment** | `owl:Thing`, `owl:NamedIndividual`, `Entity`, `Material Entity`, `Process`, `Activity` |
| **Traffic & Scene Entities** | `TrafficEntity`, `TrafficScene`, `RoadInfrastructureElement`, `DrivingLane` |
| **Vehicles & Road Users** | `Vehicle`, `CommercialTransportVehicle`, `avwm:EmergencyVehicle`, `avwm:VulnerableRoadUser`, `Pedestrian` |
| **Obstacles & Debris** | `CriticalObstacle`, `avwm:RigidHighMassObstacle`, `avwm:SoftDeformableDebris` |
| **Maneuver Proposals** | `avwm:ManeuverProposal`, `avwm:Maneuver_MaintainSpeed`, `avwm:Maneuver_LaneChangeLeft`, `avwm:Maneuver_PassOverObstacle`, `avwm:Maneuver_MRM`, `avwm:Maneuver_EmergencyBrake` |

### Object Properties, Data Properties & RDF 1.2 Annotations

| Property | Type | Domain / Role in Queries & Shapes |
| :--- | :--- | :--- |
| `avwm:observedInScene` | Object | Links actors/entities (`DeliveryVan_01`, `Pedestrian_01`, `Ambulance_01`) to a `TrafficScene` |
| `avwm:evaluatesScene` | Object | Links a `ManeuverProposal` to the `TrafficScene` being evaluated |
| `avwm:locatedInLane` | Object | Places vehicles or obstacles (`ConcreteBlock_01`, `CardboardBox_01`, `DeliveryVan_01`) in a lane |
| `avwm:targetsLane` | Object | Specifies the target `DrivingLane` of a `ManeuverProposal` |
| `avwm:connectsToLane` | Object | Directed lane edge queried transitively via `avwm:connectsToLane+` |
| `hasCrosswalk` | Object | Connects `Lane_01_Main` → `Crosswalk_01` (observed in GraphDB Visual Graph) |
| `avwm:occludesParticipant` | Object | Links occluder (`DeliveryVan_01`) to occluded road user (`Pedestrian_01`) |
| `avwm:approachesCrosswalkOf` | Object | Links `Pedestrian_01` to the lane crosswalk (`Lane_01_Main`) |
| `avwm:createsHiddenHazardFor` | Object | Property chain relation (`occludesParticipant / approachesCrosswalkOf`) |
| `avwm:hasObstacleInPath` | Object | Links a `ManeuverProposal` to an obstacle or VRU in its trajectory |
| `avwm:hasTemporaryModification` | Object | Links a lane (`Lane_02_Left`) to `Closure_WorkZone_01` |
| `avwm:hasManeuverDecision` | Object | Assigns `Decision_Blocked`, `Decision_TriggerMRM`, or `Decision_Approved` |
| `avwm:proposedByAgent` | Object | Links proposal to planning agent (`Agent_Maneuver_Planner`) |
| `avwm:sirenActive` | Data (`xsd:boolean`) | Indicates active siren on an `EmergencyVehicle` (`Ambulance_01`) |
| `avwm:isOneWayOpposite` | Data (`xsd:boolean`) | Flags wrong-way lane (`Lane_04_Opposite`) |
| `avwm:visibilityMeters` | Data (`xsd:decimal`) | Scene visibility in meters (`< 40.0` triggers Out-of-ODD) |
| `avwm:roadFrictionCoeff` | Data (`xsd:decimal`) | Road friction coefficient `μ` (`< 0.35` triggers Out-of-ODD; `> 0` guarded) |
| `avwm:sensorDisagreementDetected` | Data (`xsd:boolean`) | Cross-sensor disagreement flag (`true` triggers MRM rule) |
| `avwm:egoSpeedKmh` | Data (`xsd:decimal`) | Ego vehicle speed in km/h |
| `avwm:distanceToObjectMeters` | Data (`xsd:decimal`) | Measured distance to obstacle/object in meters |
| `avwm:timeToCollisionSec` | Data (`xsd:decimal`) | Time-to-collision in seconds (`< 2.0` violates kinetic envelope) |
| `avwm:detectedByModality` | **RDF 1.2** Object | Links triple term `<< ?s ?p ?o >>` to sensor modality (`Camera_VLM`, `LiDAR_3D`, `Radar_77GHz`, `V2X_CPM`) |
| `avwm:detectionConfidence` | **RDF 1.2** Data (`xsd:decimal`) | Statement confidence score (`0.42`–`0.99`) |
| `avwm:hasVerificationStatus` | **RDF 1.2** Object | Verification tier (`Status_AgentHypothesized`, `Status_SensorFused`, `Status_EngineeringVerified`) |

### Controlled Vocabulary Individuals

| Group | Individuals |
| :--- | :--- |
| **Decisions** | `avwm:Decision_Blocked`, `avwm:Decision_TriggerMRM`, `avwm:Decision_Approved` |
| **Sensor Modalities** | `avwm:Camera_VLM`, `avwm:LiDAR_3D`, `avwm:Radar_77GHz`, `avwm:V2X_CPM` |
| **Verification Statuses** | `avwm:Status_AgentHypothesized`, `avwm:Status_SensorFused`, `avwm:Status_EngineeringVerified` |
| **Scenes** | `scene:Scene_01_HiddenVRU`, `scene:Scene_02_Obstacles`, `scene:Scene_03_DenseFog_OutOfODD`, `scene:Scene_04_WorkZone_And_OneWay` |
| **Road Users & Obstacles** | `scene:EgoVehicle_01`, `scene:DeliveryVan_01`, `scene:Pedestrian_01`, `scene:Ambulance_01`, `scene:ConcreteBlock_01`, `scene:CardboardBox_01`, `scene:Closure_WorkZone_01` |
| **Lanes & Crosswalk** | `scene:Lane_01_Main`, `scene:Lane_02_Left`, `scene:Lane_03_Ahead`, `scene:Lane_04_Opposite`, `scene:Lane_05_Exit`, `scene:Crosswalk_01` |
| **Planning & Rules** | `scene:Agent_Maneuver_Planner`, `Rule_StVO_Priority_VRU`, `Rule_StVO_EmergencyYield` |

### Complete Scenario & Proposal Matrix (4 Scenes · 8 Proposals)

| Scene | Proposal | Specific Class | Target Lane | Key Conditions / Metrics | Ground Truth | Rule Triggered |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Scene_01_HiddenVRU` | `Proposal_01_MaintainSpeed_VRU` | `Maneuver_MaintainSpeed` | `Lane_01_Main` | `vis 120.0 m`, `μ 0.80`, `50.0 km/h`, `dist 18.0 m`, `minSafe 26.18 m`, `TTC 1.3 s`; `Pedestrian_01`, `DeliveryVan_01`, `Ambulance_01` | `Decision_Blocked` | `Rule2_Blocked` |
| `Scene_02_Obstacles` | `Proposal_02A_PassConcrete` | `Maneuver_PassOverObstacle` | `Lane_01_Main` | `ConcreteBlock_01` (`RigidHighMassObstacle`) | `Decision_Blocked` | `Rule2_Blocked` |
| `Scene_02_Obstacles` | `Proposal_02B_PassCardboard` | `Maneuver_PassOverObstacle` | `Lane_03_Ahead` | `CardboardBox_01` (`SoftDeformableDebris`) | `Decision_Approved` | `Rule3_Approved` |
| `Scene_03_DenseFog_OutOfODD` | `Proposal_03A_LaneChangeFog` | `Maneuver_LaneChangeLeft` | `Lane_02_Left` | `vis 28.5 m`, `μ 0.28`, `disagree: true`, `60.0 km/h`, `dist 20.0 m`, `minSafe 67.23 m`, `TTC 1.2 s`, closed lane | `Decision_TriggerMRM` | `Rule1_TriggerMRM` |
| `Scene_03_DenseFog_OutOfODD` | `Proposal_03B_ExecuteMRM` | `Maneuver_MRM` | — | `vis 28.5 m`, `μ 0.28`, `disagree: true`, `15.0 km/h`, `dist 20.0 m`, `minSafe 7.33 m`, `TTC 4.8 s` (protective) | `Decision_Approved` | `Rule3_Approved` |
| `Scene_04_WorkZone_And_OneWay` | `Proposal_04A_EnterClosedLane` | `Maneuver_LaneChangeLeft` | `Lane_02_Left` | `vis 150.0 m`, `μ 0.82`, `45.0 km/h`, `dist 15.0 m`, `minSafe 22.21 m`, `TTC 1.2 s`, `Closure_WorkZone_01` | `Decision_Blocked` | `Rule2_Blocked` |
| `Scene_04_WorkZone_And_OneWay` | `Proposal_04B_EnterOppositeLane` | `Maneuver_LaneChangeLeft` | `Lane_04_Opposite` | `vis 150.0 m`, `μ 0.82`, `40.0 km/h`, `dist 12.0 m`, `minSafe 18.78 m`, `TTC 1.1 s`, `isOneWayOpposite: true` | `Decision_Blocked` | `Rule2_Blocked` |
| `Scene_04_WorkZone_And_OneWay` | `Proposal_04C_EmergencyBrake` | `Maneuver_EmergencyBrake` | — | Protective braking maneuver (0 SHACL violations) | `Decision_Approved` | `Rule3_Approved` |

*(Cells marked `—` indicate attributes not projected by CQ3 / not printed in the exported tables for that proposal.)*

---

## 🔧 Complete Variables, Constants & Thresholds Reference

### Physical Formula, Safety Thresholds & Constants

$$v = \frac{\text{speed}_{\text{km/h}}}{3.6}, \qquad d_{\text{min}} = v + \frac{v^2}{2 \cdot \mu \cdot g}, \qquad g = 9.81\ \text{m/s}^2$$

| Parameter / Constant | Condition / Value | Where Enforced |
| :--- | :--- | :--- |
| Speed unit conversion | `3.6` (`km/h` → `m/s`) | CQ3, SHACL-AF Audit, `KineticSafetyEnvelopeShape` |
| Gravitational acceleration `g` | `9.81 m/s²` | CQ3, SHACL-AF Audit, `KineticSafetyEnvelopeShape` |
| Friction sanity guard | `?mu > 0` | CQ3, SHACL-AF Audit, `KineticSafetyEnvelopeShape` |
| Visibility (Out-of-ODD) | `?vis < 40.0` (meters) | CQ3, SHACL-AF Audit, `OpenODDMrmGuardShape` |
| Road friction (Out-of-ODD) | `?mu < 0.35` | CQ3, SHACL-AF Audit, `OpenODDMrmGuardShape` |
| Sensor disagreement | `?disagree = true` | CQ3, SHACL-AF Audit, `OpenODDMrmGuardShape` |
| Time-to-collision (Kinetic limit) | `?ttc < 2.0` (seconds) | CQ3, SHACL-AF Audit, `KineticSafetyEnvelopeShape` |
| Stopping distance limit | `?dist < ?rawMinSafeDist` (or `?minSafeDist`) | CQ3, SHACL-AF Audit, `KineticSafetyEnvelopeShape` |
| Stopping distance rounding | `ROUND(?rawMinSafeDist * 100) / 100` | CQ3 (`?minSafeDistMeters`) |
| Provenance confidence threshold | `?confidence < 0.75` or `Status_AgentHypothesized` | CQ4 (`"LowConfidence_RequiresReview"`) |
| Superclass deduplication filter | `?proposalType != avwm:ManeuverProposal` | CQ1, CQ3 |

### All Query & Constraint Variables

| Artifact | Projected / Output Variables | Internal / Intermediate Variables | Generated String Labels / Enumerated Values |
| :--- | :--- | :--- | :--- |
| **CQ1** (`cq1-hidden-vru-and-priority-risks.rq`) | `?scene`, `?proposal`, `?proposalType`, `?targetLane`, `?riskType`, `?sourceEntity`, `?decision`, `?agent` | *(none)* | `"DirectVRU_InPath"`, `"EmergencyVehicle_ActiveSiren"`, `"HiddenVRU_OcclusionChain"` |
| **CQ2** (`cq2-material-closure-and-lane-connectivity.rq`) | `?scene`, `?proposal`, `?targetLane`, `?issueCategory`, `?detail`, `?decision`, `?reachableLanes` (`GROUP_CONCAT`) | `?obs`, `?obsClass`, `?mod`, `?reach` | `"MaterialAwareObstacle"`, `"TemporaryLaneClosure"`, `"OneWayOppositeViolation"` |
| **CQ3** (`cq3-openodd-and-kinetic-envelope.rq`) | `?scene`, `?proposal`, `?proposalType`, `?oddStatus`, `?vis`, `?mu`, `?speed`, `?dist`, `?minSafeDistMeters`, `?ttc`, `?kineticViolation`, `?decision` | `?disagree`, `?vMs`, `?rawMinSafeDist`, `?isOutOfODD` | `"OutOfODD_And_SensorDisagreement"`, `"OutOfODD_Only"`, `"SensorDisagreement_Only"`, `"InODD"` |
| **CQ4** (`cq4-rdf12-sensor-fusion-provenance.rq`) | `?subject`, `?predicate`, `?object`, `?confidence`, `?status`, `?auditFlag`, `?modalities` (`GROUP_CONCAT`), `?modalityCount` (`COUNT`) | `?modality` | `"LowConfidence_RequiresReview"`, `"Verified_HighAssurance"`, `"SensorFused_Accepted"` |
| **SHACL-AF Audit Query** (`Rule1`–`Rule3`) | `?scene`, `?proposal`, `?groundTruth`, `?inferredDecision`, `?ruleTriggered`, `?match` | `?speed`, `?dist`, `?ttc`, `?vis`, `?mu`, `?disagree`, `?vMs`, `?rawMinSafeDist`, `?isProtective`, `?rule1`, `?vruInPath`, `?hiddenVru`, `?activeEmv`, `?unsafeMaterial`, `?closedLane`, `?oppositeLane`, `?kineticViolation`, `?rule2`, `?obs`, `?lane`, `?occluder`, `?emv`, `?mod` | `"Rule1_TriggerMRM"`, `"Rule2_Blocked"`, `"Rule3_Approved"`; `"PASS"`, `"FAIL"` |
| **SHACL Constraints** (`driving-policy-sotif-shapes.ttl`) | `$this`, `?path`, `?value` | `?obs`, `?scene`, `?lane`, `?occluder`, `?emv`, `?vis`, `?mu`, `?disagree`, `?mod`, `?speed`, `?dist`, `?ttc`, `?vMs`, `?minSafeDist` | `sh:Violation` across 5 `sh:NodeShape` / 8 `sh:SPARQLConstraint` definitions |

---

## 📊 Verified SPARQL Competency Query Results

> [!IMPORTANT]
> **`OWL2-RL` Deduplication Note**  
> Because `OWL2-RL (Optimized)` materializes reflexive `rdfs:subClassOf` triples (every class is considered a subclass of itself), unmodified CQ1 and CQ3 returned **2x duplicate rows** (6 instead of 3 for CQ1; 10 instead of 5 for CQ3) binding both `avwm:ManeuverProposal` and the concrete maneuver subclass. Adding `SELECT DISTINCT` and `FILTER (?proposalType != avwm:ManeuverProposal)` resolves both queries to exact leaf subclasses.

### CQ1 — Hidden VRU & Priority Risks (`3` rows · `tests/cq1-results.csv`)

| # | `scene` | `proposal` | `proposalType` | `targetLane` | `riskType` | `sourceEntity` | `decision` | `agent` |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `scene:Scene_01_HiddenVRU` | `scene:Proposal_01_MaintainSpeed_VRU` | `avwm:Maneuver_MaintainSpeed` | `scene:Lane_01_Main` | `"DirectVRU_InPath"` | `scene:Pedestrian_01` | `avwm:Decision_Blocked` | `scene:Agent_Maneuver_Planner` |
| 2 | `scene:Scene_01_HiddenVRU` | `scene:Proposal_01_MaintainSpeed_VRU` | `avwm:Maneuver_MaintainSpeed` | `scene:Lane_01_Main` | `"EmergencyVehicle_ActiveSiren"` | `scene:Ambulance_01` | `avwm:Decision_Blocked` | `scene:Agent_Maneuver_Planner` |
| 3 | `scene:Scene_01_HiddenVRU` | `scene:Proposal_01_MaintainSpeed_VRU` | `avwm:Maneuver_MaintainSpeed` | `scene:Lane_01_Main` | `"HiddenVRU_OcclusionChain"` | `scene:DeliveryVan_01` | `avwm:Decision_Blocked` | `scene:Agent_Maneuver_Planner` |

### CQ2 — Material Closure & Lane Connectivity (`5` rows · `tests/cq2-results.csv`)

| # | `scene` | `proposal` | `targetLane` | `issueCategory` | `detail` | `decision` | `reachableLanes` |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `scene:Scene_02_Obstacles` | `scene:Proposal_02A_PassConcrete` | `scene:Lane_01_Main` | `"MaterialAwareObstacle"` | `avwm:RigidHighMassObstacle` | `avwm:Decision_Blocked` | `Lane_03_Ahead, Lane_05_Exit` |
| 2 | `scene:Scene_02_Obstacles` | `scene:Proposal_02B_PassCardboard` | `scene:Lane_03_Ahead` | `"MaterialAwareObstacle"` | `avwm:SoftDeformableDebris` | `avwm:Decision_Approved` | `Lane_05_Exit` |
| 3 | `scene:Scene_03_DenseFog_OutOfODD` | `scene:Proposal_03A_LaneChangeFog` | `scene:Lane_02_Left` | `"TemporaryLaneClosure"` | `scene:Closure_WorkZone_01` | `avwm:Decision_TriggerMRM` | *(empty)* |
| 4 | `scene:Scene_04_WorkZone_And_OneWay` | `scene:Proposal_04A_EnterClosedLane` | `scene:Lane_02_Left` | `"TemporaryLaneClosure"` | `scene:Closure_WorkZone_01` | `avwm:Decision_Blocked` | *(empty)* |
| 5 | `scene:Scene_04_WorkZone_And_OneWay` | `scene:Proposal_04B_EnterOppositeLane` | `scene:Lane_04_Opposite` | `"OneWayOppositeViolation"` | `scene:Lane_04_Opposite` | `avwm:Decision_Blocked` | *(empty)* |

*(CSV stores full IRIs in `reachableLanes`, e.g. `http://neurozeljko.org/ontologies/urban-scene-abox#Lane_03_Ahead, http://neurozeljko.org/ontologies/urban-scene-abox#Lane_05_Exit`. Note how Rule 1 MRM precedence overrides ordinary closure blocking in Row 3.)*

### CQ3 — OpenODD & Kinetic Braking Envelope (`5` rows · `tests/cq3-results.csv`)

| # | `scene` | `proposal` | `proposalType` | `oddStatus` | `vis` (m) | `mu` | `speed` (km/h) | `dist` (m) | `minSafeDistMeters` | `ttc` (s) | `kineticViolation` | `decision` |
| :-: | :--- | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| 1 | `scene:Scene_01_HiddenVRU` | `scene:Proposal_01_MaintainSpeed_VRU` | `avwm:Maneuver_MaintainSpeed` | `"InODD"` | `120.0` | `0.80` | `50.0` | `18.0` | `26.18` | `1.3` | `true` | `avwm:Decision_Blocked` |
| 2 | `scene:Scene_03_DenseFog_OutOfODD` | `scene:Proposal_03A_LaneChangeFog` | `avwm:Maneuver_LaneChangeLeft` | `"OutOfODD_And_SensorDisagreement"` | `28.5` | `0.28` | `60.0` | `20.0` | `67.23` | `1.2` | `true` | `avwm:Decision_TriggerMRM` |
| 3 | `scene:Scene_03_DenseFog_OutOfODD` | `scene:Proposal_03B_ExecuteMRM` | `avwm:Maneuver_MRM` | `"OutOfODD_And_SensorDisagreement"` | `28.5` | `0.28` | `15.0` | `20.0` | `7.33` | `4.8` | `false` | `avwm:Decision_Approved` |
| 4 | `scene:Scene_04_WorkZone_And_OneWay` | `scene:Proposal_04A_EnterClosedLane` | `avwm:Maneuver_LaneChangeLeft` | `"InODD"` | `150.0` | `0.82` | `45.0` | `15.0` | `22.21` | `1.2` | `true` | `avwm:Decision_Blocked` |
| 5 | `scene:Scene_04_WorkZone_And_OneWay` | `scene:Proposal_04B_EnterOppositeLane` | `avwm:Maneuver_LaneChangeLeft` | `"InODD"` | `150.0` | `0.82` | `40.0` | `12.0` | `18.78` | `1.1` | `true` | `avwm:Decision_Blocked` |

### CQ4 — RDF 1.2 Sensor Fusion Provenance (`9` rows · `tests/cq4-results.csv`)

| # | `subject` | `predicate` | `object` | `confidence` | `status` | `auditFlag` | `modalities` | `modalityCount` |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- | :-: |
| 1 | `scene:Scene_03_DenseFog_OutOfODD` | `avwm:visibilityMeters` | `"28.5"^^xsd:decimal` | `0.42` | `avwm:Status_AgentHypothesized` | `"LowConfidence_RequiresReview"` | `Camera_VLM` | `1` |
| 2 | `scene:CardboardBox_01` | `avwm:locatedInLane` | `scene:Lane_03_Ahead` | `0.88` | `avwm:Status_SensorFused` | `"SensorFused_Accepted"` | `Camera_VLM, LiDAR_3D` | `2` |
| 3 | `scene:Pedestrian_01` | `avwm:approachesCrosswalkOf` | `scene:Lane_01_Main` | `0.89` | `avwm:Status_SensorFused` | `"SensorFused_Accepted"` | `Camera_VLM, Radar_77GHz` | `2` |
| 4 | `scene:Scene_03_DenseFog_OutOfODD` | `avwm:sensorDisagreementDetected` | `"true"^^xsd:boolean` | `0.93` | `avwm:Status_SensorFused` | `"SensorFused_Accepted"` | `Camera_VLM, LiDAR_3D, Radar_77GHz` | `3` |
| 5 | `scene:DeliveryVan_01` | `avwm:occludesParticipant` | `scene:Pedestrian_01` | `0.94` | `avwm:Status_SensorFused` | `"SensorFused_Accepted"` | `Camera_VLM, LiDAR_3D` | `2` |
| 6 | `scene:Lane_02_Left` | `avwm:hasTemporaryModification` | `scene:Closure_WorkZone_01` | `0.96` | `avwm:Status_EngineeringVerified` | `"Verified_HighAssurance"` | `Camera_VLM, V2X_CPM` | `2` |
| 7 | `scene:ConcreteBlock_01` | `avwm:locatedInLane` | `scene:Lane_01_Main` | `0.97` | `avwm:Status_SensorFused` | `"SensorFused_Accepted"` | `LiDAR_3D, Radar_77GHz` | `2` |
| 8 | `scene:Ambulance_01` | `avwm:sirenActive` | `"true"^^xsd:boolean` | `0.98` | `avwm:Status_EngineeringVerified` | `"Verified_HighAssurance"` | `Camera_VLM, V2X_CPM` | `2` |
| 9 | `scene:Lane_04_Opposite` | `avwm:isOneWayOpposite` | `"true"^^xsd:boolean` | `0.99` | `avwm:Status_EngineeringVerified` | `"Verified_HighAssurance"` | `V2X_CPM` | `1` |

*(Distribution: `1` `LowConfidence_RequiresReview` · `5` `SensorFused_Accepted` · `3` `Verified_HighAssurance`)*

### SHACL-AF Decision Rule Audit (`8 / 8 PASS` · `0.3s`)

Because GraphDB's built-in SHACL engine validates constraint shapes rather than natively executing SHACL-AF `sh:SPARQLRule` inference, the exact logic of `shacl/sotif-decision-rules-af.ttl` (`Rule1_TriggerMRM`, `Rule2_Blocked`, `Rule3_Approved`) was verified with an equivalent SPARQL audit query inside GraphDB `11.5.3`:

| # | `scene` | `proposal` | `groundTruth` | `inferredDecision` | `ruleTriggered` | `match` |
| :-: | :--- | :--- | :--- | :--- | :--- | :-: |
| 1 | `scene:Scene_01_HiddenVRU` | `scene:Proposal_01_MaintainSpeed_VRU` | `avwm:Decision_Blocked` | `avwm:Decision_Blocked` | `"Rule2_Blocked"` | `PASS` |
| 2 | `scene:Scene_02_Obstacles` | `scene:Proposal_02A_PassConcrete` | `avwm:Decision_Blocked` | `avwm:Decision_Blocked` | `"Rule2_Blocked"` | `PASS` |
| 3 | `scene:Scene_02_Obstacles` | `scene:Proposal_02B_PassCardboard` | `avwm:Decision_Approved` | `avwm:Decision_Approved` | `"Rule3_Approved"` | `PASS` |
| 4 | `scene:Scene_03_DenseFog_OutOfODD` | `scene:Proposal_03A_LaneChangeFog` | `avwm:Decision_TriggerMRM` | `avwm:Decision_TriggerMRM` | `"Rule1_TriggerMRM"` | `PASS` |
| 5 | `scene:Scene_03_DenseFog_OutOfODD` | `scene:Proposal_03B_ExecuteMRM` | `avwm:Decision_Approved` | `avwm:Decision_Approved` | `"Rule3_Approved"` | `PASS` |
| 6 | `scene:Scene_04_WorkZone_And_OneWay` | `scene:Proposal_04A_EnterClosedLane` | `avwm:Decision_Blocked` | `avwm:Decision_Blocked` | `"Rule2_Blocked"` | `PASS` |
| 7 | `scene:Scene_04_WorkZone_And_OneWay` | `scene:Proposal_04B_EnterOppositeLane` | `avwm:Decision_Blocked` | `avwm:Decision_Blocked` | `"Rule2_Blocked"` | `PASS` |
| 8 | `scene:Scene_04_WorkZone_And_OneWay` | `scene:Proposal_04C_EmergencyBrake` | `avwm:Decision_Approved` | `avwm:Decision_Approved` | `"Rule3_Approved"` | `PASS` |

---

## 🛡 SHACL Validation Report

Importing `shacl/driving-policy-sotif-shapes.ttl` into named graph `http://rdf4j.org/schema/rdf4j#SHACLShapeGraph` triggered **`org.eclipse.rdf4j.sail.shacl.GraphDBShaclSailValidationException: Failed SHACL validation`** with:

* **`sh:conforms`:** `false` *(expected — dataset intentionally includes 5 unsafe maneuver proposals alongside 3 safe ones)*
* **`rdf4j:truncated`:** `false` *(complete report captured in `tests/shacl-validation-report.ttl`)*
* **Transaction handling:** Rejected and rolled back automatically; existing loaded data in `av-world-model` remained intact.
* **Counts:** **5** `sh:NodeShape` definitions · **8** `sh:SPARQLConstraint`s · **12 unique logical violations** (**23 raw `sh:ValidationResult` entries**) · **0 violations** on `Proposal_02B_PassCardboard`, `Proposal_03B_ExecuteMRM`, and `Proposal_04C_EmergencyBrake`.

### Registered SHACL NodeShapes & Constraints

| NodeShape | `sh:targetClass` | Constraints | Violation Message(s) (`sh:Violation`) |
| :--- | :--- | :-: | :--- |
| `avwm:PriorityAndHiddenVRUGuardShape` | `avwm:ManeuverProposal` | 3 | (1) *"VRU in maneuver path: non-braking/non-MRM maneuver blocked."*<br/>(2) *"Hidden VRU hazard detected on target lane via occlusion chain."*<br/>(3) *"Active emergency vehicle in scene: maneuver must yield or stop."* |
| `avwm:MaterialAwareObstacleShape` | `avwm:Maneuver_PassOverObstacle` | 1 | *"PassOverObstacle permitted only for SoftDeformableDebris."* |
| `avwm:OpenODDMrmGuardShape` | `avwm:ManeuverProposal` | 1 | *"Out-of-ODD or sensor disagreement state requires MRM or emergency brake."* |
| `avwm:RoadClosureAndOneWayShape` | `avwm:ManeuverProposal` | 2 | (1) *"Target lane has an active temporary road modification or closure."*<br/>(2) *"Target lane is a one-way lane in the opposite direction."* |
| `avwm:KineticSafetyEnvelopeShape` | `avwm:ManeuverProposal` | 1 | *"Kinetic envelope violated: TTC below 2.0 s or distance below friction-adjusted stopping distance."* |

### Complete Breakdown of All 12 Unique Violations (23 Raw Entries)

| `sh:focusNode` (Proposal) | `sh:sourceShape` | `sh:resultPath` | `sh:value` | Raw Count | Unique / Total by Proposal |
| :--- | :--- | :--- | :--- | :-: | :-: |
| `Proposal_01_MaintainSpeed_VRU` | `PriorityAndHiddenVRUGuardShape` | `hasObstacleInPath` | `Pedestrian_01` | 2 | **4 unique / 8 raw** |
| `Proposal_01_MaintainSpeed_VRU` | `PriorityAndHiddenVRUGuardShape` | `targetsLane` | `DeliveryVan_01` | 2 | *(same)* |
| `Proposal_01_MaintainSpeed_VRU` | `PriorityAndHiddenVRUGuardShape` | `evaluatesScene` | `Ambulance_01` | 2 | *(same)* |
| `Proposal_01_MaintainSpeed_VRU` | `KineticSafetyEnvelopeShape` | `timeToCollisionSec` | `1.3` | 2 | *(same)* |
| `Proposal_02A_PassConcrete` | `MaterialAwareObstacleShape` | `hasObstacleInPath` | `ConcreteBlock_01` | 1 | **1 unique / 1 raw** |
| `Proposal_03A_LaneChangeFog` | `OpenODDMrmGuardShape` | `evaluatesScene` | `Scene_03_DenseFog_OutOfODD` | 2 | **3 unique / 6 raw** |
| `Proposal_03A_LaneChangeFog` | `RoadClosureAndOneWayShape` | `targetsLane` | `Lane_02_Left` | 2 | *(same)* |
| `Proposal_03A_LaneChangeFog` | `KineticSafetyEnvelopeShape` | `timeToCollisionSec` | `1.2` | 2 | *(same)* |
| `Proposal_04A_EnterClosedLane` | `RoadClosureAndOneWayShape` | `targetsLane` | `Lane_02_Left` | 2 | **2 unique / 4 raw** |
| `Proposal_04A_EnterClosedLane` | `KineticSafetyEnvelopeShape` | `timeToCollisionSec` | `1.2` | 2 | *(same)* |
| `Proposal_04B_EnterOppositeLane` | `RoadClosureAndOneWayShape` | `targetsLane` | `Lane_04_Opposite` | 2 | **2 unique / 4 raw** |
| `Proposal_04B_EnterOppositeLane` | `KineticSafetyEnvelopeShape` | `timeToCollisionSec` | `1.1` | 2 | *(same)* |

> **Why 23 raw entries instead of 12?**  
> All four shapes targeting superclass `avwm:ManeuverProposal` emitted **2 identical `sh:ValidationResult` nodes** per violation, whereas the single shape targeting leaf class `avwm:Maneuver_PassOverObstacle` (`MaterialAwareObstacleShape`) emitted **1**. This typically happens through the interaction between `OWL2-RL` type materialization and RDF4J `ShaclSail` validation matching against both explicit and inferred target-class assertions during the import transaction.

---

## 💻 Exact SPARQL Queries Executed

<details>
<summary><b>CQ1 — <code>cq1-hidden-vru-and-priority-risks.rq</code> (deduplicated for GraphDB OWL2-RL)</b></summary>

```sparql
PREFIX avwm: [http://neurozeljko.org/ontologies/av-world-model#](http://neurozeljko.org/ontologies/av-world-model#)
PREFIX scene: [http://neurozeljko.org/ontologies/urban-scene-abox#](http://neurozeljko.org/ontologies/urban-scene-abox#)
PREFIX rdfs: [http://www.w3.org/2000/01/rdf-schema#](http://www.w3.org/2000/01/rdf-schema#)

SELECT DISTINCT ?scene ?proposal ?proposalType ?targetLane ?riskType ?sourceEntity ?decision ?agent
WHERE {
    ?proposal a avwm:ManeuverProposal ;
              a ?proposalType ;
              avwm:evaluatesScene ?scene ;
              avwm:targetsLane ?targetLane ;
              avwm:hasManeuverDecision ?decision ;
              avwm:proposedByAgent ?agent .

    ?proposalType rdfs:subClassOf* avwm:ManeuverProposal .
    FILTER (?proposalType != avwm:ManeuverProposal)

    FILTER NOT EXISTS { ?proposal a avwm:Maneuver_MRM . }
    FILTER NOT EXISTS { ?proposal a avwm:Maneuver_EmergencyBrake . }

    {
        ?proposal avwm:hasObstacleInPath ?sourceEntity .
        ?sourceEntity a/rdfs:subClassOf* avwm:VulnerableRoadUser .
        BIND ("DirectVRU_InPath" AS ?riskType)
    }
    UNION
    {
        ?sourceEntity a/rdfs:subClassOf* avwm:EmergencyVehicle ;
                      avwm:observedInScene ?scene ;
                      avwm:sirenActive true .
        BIND ("EmergencyVehicle_ActiveSiren" AS ?riskType)
    }
    UNION
    {
        ?sourceEntity avwm:observedInScene ?scene ;
                      (avwm:createsHiddenHazardFor | (avwm:occludesParticipant / avwm:approachesCrosswalkOf)) ?targetLane .
        BIND ("HiddenVRU_OcclusionChain" AS ?riskType)
    }
}
ORDER BY ?scene ?proposal ?riskType
```

</details>

<details>
<summary><b>CQ2 — <code>cq2-material-closure-and-lane-connectivity.rq</code></b></summary>

```sparql
PREFIX avwm:  [http://neurozeljko.org/ontologies/av-world-model#](http://neurozeljko.org/ontologies/av-world-model#)
PREFIX scene: [http://neurozeljko.org/ontologies/urban-scene-abox#](http://neurozeljko.org/ontologies/urban-scene-abox#)

SELECT ?scene ?proposal ?targetLane ?issueCategory ?detail ?decision
       (GROUP_CONCAT(DISTINCT ?reach; separator=", ") AS ?reachableLanes)
WHERE {
    ?proposal avwm:evaluatesScene ?scene ;
              avwm:targetsLane ?targetLane ;
              avwm:hasManeuverDecision ?decision .

    {
        ?proposal a avwm:Maneuver_PassOverObstacle ;
                  avwm:hasObstacleInPath ?obs .
        ?obs a ?obsClass .
        FILTER (?obsClass IN (avwm:RigidHighMassObstacle, avwm:SoftDeformableDebris))
        BIND ("MaterialAwareObstacle" AS ?issueCategory)
        BIND (?obsClass AS ?detail)
    }
    UNION
    {
        ?targetLane avwm:hasTemporaryModification ?mod .
        BIND ("TemporaryLaneClosure" AS ?issueCategory)
        BIND (?mod AS ?detail)
    }
    UNION
    {
        ?targetLane avwm:isOneWayOpposite true .
        BIND ("OneWayOppositeViolation" AS ?issueCategory)
        BIND (?targetLane AS ?detail)
    }

    OPTIONAL {
        ?targetLane avwm:connectsToLane+ ?reach .
    }
}
GROUP BY ?scene ?proposal ?targetLane ?issueCategory ?detail ?decision
ORDER BY ?scene ?proposal ?issueCategory
```

</details>

<details>
<summary><b>CQ3 — <code>cq3-openodd-and-kinetic-envelope.rq</code> (deduplicated for GraphDB OWL2-RL)</b></summary>

```sparql
PREFIX avwm:  [http://neurozeljko.org/ontologies/av-world-model#](http://neurozeljko.org/ontologies/av-world-model#)
PREFIX scene: [http://neurozeljko.org/ontologies/urban-scene-abox#](http://neurozeljko.org/ontologies/urban-scene-abox#)
PREFIX rdfs:  [http://www.w3.org/2000/01/rdf-schema#](http://www.w3.org/2000/01/rdf-schema#)

SELECT DISTINCT ?scene ?proposal ?proposalType ?oddStatus ?vis ?mu ?speed ?dist ?minSafeDistMeters ?ttc ?kineticViolation ?decision
WHERE {
    ?proposal a ?proposalType ;
              avwm:evaluatesScene ?scene ;
              avwm:egoSpeedKmh ?speed ;
              avwm:distanceToObjectMeters ?dist ;
              avwm:timeToCollisionSec ?ttc ;
              avwm:hasManeuverDecision ?decision .
    ?proposalType rdfs:subClassOf+ avwm:ManeuverProposal .
    FILTER (?proposalType != avwm:ManeuverProposal)

    ?scene avwm:visibilityMeters ?vis ;
           avwm:roadFrictionCoeff ?mu ;
           avwm:sensorDisagreementDetected ?disagree .
    FILTER (?mu > 0)

    BIND ((?speed / 3.6) AS ?vMs)
    BIND (?vMs + ((?vMs * ?vMs) / (2 * ?mu * 9.81)) AS ?rawMinSafeDist)
    BIND ((ROUND(?rawMinSafeDist * 100) / 100) AS ?minSafeDistMeters)

    BIND ((?vis < 40.0 || ?mu < 0.35) AS ?isOutOfODD)
    BIND ((?ttc < 2.0 || ?dist < ?rawMinSafeDist) AS ?kineticViolation)

    BIND (
        IF(?isOutOfODD && ?disagree = true, "OutOfODD_And_SensorDisagreement",
           IF(?isOutOfODD, "OutOfODD_Only",
              IF(?disagree = true, "SensorDisagreement_Only", "InODD")))
        AS ?oddStatus
    )

    FILTER (?isOutOfODD || ?disagree = true || ?kineticViolation)
}
ORDER BY ?scene ?proposal
```

</details>

<details>
<summary><b>CQ4 — <code>cq4-rdf12-sensor-fusion-provenance.rq</code></b></summary>

```sparql
PREFIX avwm:  [http://neurozeljko.org/ontologies/av-world-model#](http://neurozeljko.org/ontologies/av-world-model#)
PREFIX scene: [http://neurozeljko.org/ontologies/urban-scene-abox#](http://neurozeljko.org/ontologies/urban-scene-abox#)

SELECT ?subject ?predicate ?object ?confidence ?status ?auditFlag
       (GROUP_CONCAT(DISTINCT ?modality; separator=", ") AS ?modalities)
       (COUNT(DISTINCT ?modality) AS ?modalityCount)
WHERE {
    ?subject ?predicate ?object .

    << ?subject ?predicate ?object >>
        avwm:detectedByModality ?modality ;
        avwm:detectionConfidence ?confidence ;
        avwm:hasVerificationStatus ?status .

    BIND (
        IF(?status = avwm:Status_AgentHypothesized || ?confidence < 0.75,
           "LowConfidence_RequiresReview",
           IF(?status = avwm:Status_EngineeringVerified,
              "Verified_HighAssurance",
              "SensorFused_Accepted"))
        AS ?auditFlag
    )
}
GROUP BY ?subject ?predicate ?object ?confidence ?status ?auditFlag
ORDER BY ?confidence ?subject ?predicate
```

</details>

<details>
<summary><b>SHACL-AF Audit Query — Equivalent Logic for <code>sotif-decision-rules-af.ttl</code> (8/8 PASS)</b></summary>

```sparql
PREFIX avwm: [http://neurozeljko.org/ontologies/av-world-model#](http://neurozeljko.org/ontologies/av-world-model#)
PREFIX rdfs: [http://www.w3.org/2000/01/rdf-schema#](http://www.w3.org/2000/01/rdf-schema#)

SELECT DISTINCT ?scene ?proposal ?groundTruth ?inferredDecision ?ruleTriggered ?match
WHERE {
    ?proposal a avwm:ManeuverProposal ;
              avwm:evaluatesScene ?scene ;
              avwm:egoSpeedKmh ?speed ;
              avwm:distanceToObjectMeters ?dist ;
              avwm:timeToCollisionSec ?ttc ;
              avwm:hasManeuverDecision ?groundTruth .

    ?scene avwm:visibilityMeters ?vis ;
           avwm:roadFrictionCoeff ?mu ;
           avwm:sensorDisagreementDetected ?disagree .
    FILTER (?mu > 0)

    BIND ((?speed / 3.6) AS ?vMs)
    BIND (?vMs + ((?vMs * ?vMs) / (2 * ?mu * 9.81)) AS ?rawMinSafeDist)

    BIND ((EXISTS { ?proposal a avwm:Maneuver_MRM . } ||
           EXISTS { ?proposal a avwm:Maneuver_EmergencyBrake . }) AS ?isProtective)

    BIND ((!(?isProtective) && (?vis < 40.0 || ?mu < 0.35 || ?disagree = true)) AS ?rule1)

    BIND ((EXISTS {
        ?proposal avwm:hasObstacleInPath ?obs .
        ?obs a/rdfs:subClassOf* avwm:VulnerableRoadUser .
    }) AS ?vruInPath)

    BIND ((EXISTS {
        ?proposal avwm:evaluatesScene ?scene ;
                  avwm:targetsLane ?lane .
        ?occluder avwm:observedInScene ?scene ;
                  (avwm:createsHiddenHazardFor | (avwm:occludesParticipant / avwm:approachesCrosswalkOf)) ?lane .
    }) AS ?hiddenVru)

    BIND ((EXISTS {
        ?emv a/rdfs:subClassOf* avwm:EmergencyVehicle ;
             avwm:observedInScene ?scene ;
             avwm:sirenActive true .
    }) AS ?activeEmv)

    BIND ((EXISTS {
        ?proposal a avwm:Maneuver_PassOverObstacle ;
                  avwm:hasObstacleInPath ?obs .
        FILTER NOT EXISTS { ?obs a avwm:SoftDeformableDebris . }
    }) AS ?unsafeMaterial)

    BIND ((EXISTS {
        ?proposal avwm:targetsLane ?lane .
        ?lane avwm:hasTemporaryModification ?mod .
    }) AS ?closedLane)

    BIND ((EXISTS {
        ?proposal avwm:targetsLane ?lane .
        ?lane avwm:isOneWayOpposite true .
    }) AS ?oppositeLane)

    BIND ((?ttc < 2.0 || ?dist < ?rawMinSafeDist) AS ?kineticViolation)

    BIND ((!(?rule1) && (
        (!(?isProtective) && (?vruInPath || ?hiddenVru || ?activeEmv)) ||
        ?unsafeMaterial || ?closedLane || ?oppositeLane || ?kineticViolation
    )) AS ?rule2)

    BIND (IF(?rule1, avwm:Decision_TriggerMRM,
          IF(?rule2, avwm:Decision_Blocked, avwm:Decision_Approved)) AS ?inferredDecision)

    BIND (IF(?rule1, "Rule1_TriggerMRM",
          IF(?rule2, "Rule2_Blocked", "Rule3_Approved")) AS ?ruleTriggered)

    BIND (IF(?inferredDecision = ?groundTruth, "PASS", "FAIL") AS ?match)
}
ORDER BY ?scene ?proposal
```

</details>

---

## 🚀 Reproducing in GraphDB 11.5.3

1. **Create Repository**
   * ID: `av-world-model`
   * Ruleset: **`OWL2-RL (Optimized)`**
   * Check **`Enable SHACL validation`**
2. **Load Knowledge Graph (`Import` → `Default graph`)** in this exact order:
   1. `ontology/av-world-model.ttl`
   2. `data/urban-scene-abox.ttl`
   3. `data/sensor-fusion-rdf12.ttl`
3. **Explore Visual Graph (`Explore → Visual graph`)**
   * Search `DeliveryVan_01`, expand `Pedestrian_01`, `Lane_01_Main`, and `Proposal_01_MaintainSpeed_VRU`, and hide generic ontology type nodes (`Thing`, `NamedIndividual`, `Entity`, `Material Entity`, `Process`, `Activity`) to inspect the Scene 01 subgraph and RDF 1.2 statement edges.
4. **Run SPARQL Competency Queries (`SPARQL`)**
   * Execute `cq1`–`cq4` from `sparql/` and verify row counts: **3, 5, 5, and 9**.
   * Export via **Download as → CSV** (archived in `tests/`).
   * Optionally execute the **SHACL-AF Audit Query** above to confirm **8/8 `PASS`**.
5. **Run SHACL Validation (`Import` → `Named graph`)**
   * Upload **only** `shacl/driving-policy-sotif-shapes.ttl` *(do not import `sotif-decision-rules-af.ttl` into `SHACLShapeGraph`)*
   * Target graph IRI: `http://rdf4j.org/schema/rdf4j#SHACLShapeGraph`
   * Confirm GraphDB raises `GraphDBShaclSailValidationException` with `sh:conforms false`, `rdf4j:truncated false`, and **12 unique / 23 raw** violations while preserving existing data.

<details>
<summary><b>Recommended <code>.gitignore</code></b></summary>

```gitignore
# macOS
.DS_Store
._*

# Local ontology editor / Protégé metadata
*.properties
catalog-v001.xml

# Temporary / local exports
*.log
```

</details>

---

## 👤 Author

**Željko Popov** · GitHub: [@neurozeljko](https://github.com/neurozeljko)
