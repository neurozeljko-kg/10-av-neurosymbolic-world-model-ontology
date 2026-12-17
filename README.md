# Neuro-Symbolic Autonomous Vehicle World Model Ontology

![GraphDB 11.5.3](https://img.shields.io/badge/GraphDB-11.5.3-1565C0?style=flat)
![OWL 2 RL](https://img.shields.io/badge/OWL_2-RL_Optimized-6A1B9A?style=flat)
![RDF 1.2](https://img.shields.io/badge/RDF_1.2-Triple_Terms-00897B?style=flat)
![SPARQL](https://img.shields.io/badge/SPARQL-CQ1--CQ4-2E7D32?style=flat)
![SHACL](https://img.shields.io/badge/SHACL-5_Shapes_%7C_3_Rules-D84315?style=flat)
![Audit](https://img.shields.io/badge/Decision_Audit-8%2F8_PASS-43A047?style=flat)

Knowledge graph and safety-policy model for urban autonomous vehicle maneuver verification. It combines an OWL 2 ontology, RDF 1.2 statement-level sensor fusion provenance, SHACL/SHACL-AF policy artifacts, and SPARQL competency queries tested in Ontotext GraphDB 11.5.3.

![GraphDB Visual Graph - Scene 01: Hidden VRU Occlusion and RDF 1.2 Sensor Fusion](graphdb-scene-01-hidden-vru-rdf12.png)

## Environment

- Engine: Ontotext GraphDB `11.5.3` (RDF4J `5.3.1-jakarta`, Connectors `16.8.3`, Ontop `5.5.0`, Workbench `3.5.3`)
- Repository ID: `av-world-model`
- Ruleset: `OWL2-RL (Optimized)`
- SHACL validation: Enabled

## Summary of Results

| Check | Scope | Result | Artifact |
| :--- | :--- | :--- | :--- |
| Urban scenes | `Scene_01` to `Scene_04` | 4 scenes, 8 maneuver proposals | `data/urban-scene-abox.ttl` |
| RDF 1.2 provenance | Triple terms `<< ?s ?p ?o >>` | 9 annotated triples, 4 modalities (`0.42`–`0.99`) | `data/sensor-fusion-rdf12.ttl` |
| CQ1 | Direct VRU, active siren, occlusion chain | 3 rows (`Decision_Blocked`) | `tests/cq1-results.csv` |
| CQ2 | Obstacle material, closures, lane reachability | 5 rows (`connectsToLane+`) | `tests/cq2-results.csv` |
| CQ3 | OpenODD status, friction `μ`, stopping distance, TTC | 5 rows | `tests/cq3-results.csv` |
| CQ4 | Sensor modalities, confidence, verification tier | 9 rows (1 review, 5 fused, 3 verified) | `tests/cq4-results.csv` |
| SHACL validation | `rdf4j:SHACLShapeGraph` | `sh:conforms false`, 5 shapes, 12 unique (23 raw) violations across 5 unsafe proposals; 0 on 3 safe proposals | `tests/shacl-validation-report.ttl` |
| SHACL-AF rule audit | Equivalent SPARQL query for `Rule1`–`Rule3` | 8/8 `PASS` (`0.3s`) | Listed below |

## Architecture

### Pipeline

```mermaid
flowchart LR
    subgraph Inputs["Source Artifacts"]
        TBOX["ontology/av-world-model.ttl"]
        ABOX["data/urban-scene-abox.ttl"]
        RDF12["data/sensor-fusion-rdf12.ttl"]
        SH["shacl/driving-policy-sotif-shapes.ttl"]
        AF["shacl/sotif-decision-rules-af.ttl"]
    end

    subgraph Engine["GraphDB 11.5.3"]
        DEF["Default Graph<br/>OWL2-RL (Optimized)"]
        SG["Named Graph<br/>rdf4j:SHACLShapeGraph"]
        SHSAIL["RDF4J ShaclSail"]
        SPQ["SPARQL Engine"]
    end

    subgraph Outputs["Artifacts"]
        CSV["tests/cq1–cq4-results.csv"]
        REP["tests/shacl-validation-report.ttl"]
        AUD["Decision Audit (8/8 PASS)"]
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

### Scene 01 Occlusion Chain and RDF 1.2 Provenance

```mermaid
graph LR
    VAN["DeliveryVan_01"] -- "occludesParticipant<br/>[conf: 0.94, SensorFused,<br/>Camera_VLM, LiDAR_3D]" --> PED["Pedestrian_01<br/>(VulnerableRoadUser,<br/>CriticalObstacle)"]
    PED -- "approachesCrosswalkOf<br/>[conf: 0.89, SensorFused,<br/>Camera_VLM, Radar_77GHz]" --> L1["Lane_01_Main"]
    VAN -. "createsHiddenHazardFor" .-> L1
    VAN -- "locatedInLane" --> L1
    CW["Crosswalk_01"] --> L1
    PROP["Proposal_01_MaintainSpeed_VRU<br/>(Maneuver_MaintainSpeed)"] -- "targetsLane" --> L1
    PROP -- "hasObstacleInPath" --> PED
    PROP -- "hasManeuverDecision" --> DEC["Decision_Blocked"]
    PROP -- "proposedByAgent" --> AG["Agent_Maneuver_Planner"]
    AMB["Ambulance_01<br/>(sirenActive: true,<br/>conf: 0.98, V2X_CPM)"] -- "observedInScene" --> S1["Scene_01_HiddenVRU"]
    PROP -- "evaluatesScene" --> S1
```

### Lane Topology (`avwm:connectsToLane+`)

```mermaid
flowchart LR
    subgraph Connected["Connected Corridor"]
        L1["Lane_01_Main"] --> L3["Lane_03_Ahead"] --> L5["Lane_05_Exit"]
    end
    subgraph Restricted["Restricted Lanes"]
        L2["Lane_02_Left<br/>Closure_WorkZone_01"]
        L4["Lane_04_Opposite<br/>isOneWayOpposite: true"]
    end
```

### Rule Precedence (`Rule1` -> `Rule2` -> `Rule3`)

```mermaid
flowchart TD
    START["ManeuverProposal in Scene"] --> R1{"Non-protective AND<br/>(vis < 40.0 m OR μ < 0.35 OR<br/>sensorDisagreement = true)?"}
    R1 -- "Yes" --> MRM["Rule1_TriggerMRM<br/>Decision_TriggerMRM"]
    R1 -- "No" --> R2{"Non-protective + (VRU in path OR<br/>Hidden VRU OR Active Siren)<br/>OR Non-soft PassOverObstacle<br/>OR Closed/Opposite lane<br/>OR (TTC < 2.0 s OR dist < d_min)?"}
    R2 -- "Yes" --> BLK["Rule2_Blocked<br/>Decision_Blocked"]
    R2 -- "No" --> APP["Rule3_Approved<br/>Decision_Approved"]
```

## Repository Structure

```text
10-av-neurosymbolic-world-model-ontology/
├── ontology/
│   └── av-world-model.ttl
├── data/
│   ├── urban-scene-abox.ttl
│   └── sensor-fusion-rdf12.ttl
├── shacl/
│   ├── driving-policy-sotif-shapes.ttl
│   └── sotif-decision-rules-af.ttl
├── sparql/
│   ├── cq1-hidden-vru-and-priority-risks.rq
│   ├── cq2-material-closure-and-lane-connectivity.rq
│   ├── cq3-openodd-and-kinetic-envelope.rq
│   └── cq4-rdf12-sensor-fusion-provenance.rq
├── tests/
│   ├── cq1-results.csv
│   ├── cq2-results.csv
│   ├── cq3-results.csv
│   ├── cq4-results.csv
│   └── shacl-validation-report.ttl
├── graphdb-scene-01-hidden-vru-rdf12.png
└── README.md
```

## Schema and Domain Model

### Namespaces

| Prefix | IRI | Purpose |
| :--- | :--- | :--- |
| `avwm:` | `http://neurozeljko.org/ontologies/av-world-model#` | TBox classes, properties, decisions, sensors, SHACL shapes |
| `scene:` | `http://neurozeljko.org/ontologies/urban-scene-abox#` | Scene 01–04 instances, proposals, actors, lanes |
| `prov:` | `http://www.w3.org/ns/prov#` | Provenance namespace |
| `rdfs:` | `http://www.w3.org/2000/01/rdf-schema#` | Class hierarchy traversal |
| `owl:` | `http://www.w3.org/2002/07/owl#` | OWL 2 axioms |
| `rdf:` | `http://www.w3.org/1999/02/22-rdf-syntax-ns#` | Core RDF vocabulary |
| `xsd:` | `http://www.w3.org/2001/XMLSchema#` | `decimal`, `boolean`, `integer`, `anyURI` literals |
| `sh:` | `http://www.w3.org/ns/shacl#` | SHACL shapes and validation reports |
| `rdf4j:` | `http://rdf4j.org/schema/rdf4j#` | Shapes graph IRI (`rdf4j:SHACLShapeGraph`) |
| `rsx:` | `http://rdf4j.org/shacl-extensions#` | RDF4J SHACL extensions (`rsx:shapesGraph`) |
| `dash:` | `http://datashapes.org/dash#` | DASH prefix in validation report |
| shapes base | `http://neurozeljko.org/shacl/driving-policy-sotif-shapes` | `sh:declare` prefix container for SPARQL constraints |

### Class Hierarchy

| Category | Classes |
| :--- | :--- |
| Upper / alignment | `owl:Thing`, `owl:NamedIndividual`, `Entity`, `Material Entity`, `Process`, `Activity` |
| Traffic / scene | `TrafficEntity`, `TrafficScene`, `RoadInfrastructureElement`, `DrivingLane` |
| Vehicles / users | `Vehicle`, `CommercialTransportVehicle`, `avwm:EmergencyVehicle`, `avwm:VulnerableRoadUser`, `Pedestrian` |
| Obstacles / debris | `CriticalObstacle`, `avwm:RigidHighMassObstacle`, `avwm:SoftDeformableDebris` |
| Maneuver proposals | `avwm:ManeuverProposal`, `avwm:Maneuver_MaintainSpeed`, `avwm:Maneuver_LaneChangeLeft`, `avwm:Maneuver_PassOverObstacle`, `avwm:Maneuver_MRM`, `avwm:Maneuver_EmergencyBrake` |

### Properties and RDF 1.2 Annotations

| Property | Kind | Role |
| :--- | :--- | :--- |
| `avwm:observedInScene` | Object | Links entities (`DeliveryVan_01`, `Pedestrian_01`, `Ambulance_01`) to a `TrafficScene` |
| `avwm:evaluatesScene` | Object | Links a `ManeuverProposal` to a `TrafficScene` |
| `avwm:locatedInLane` | Object | Places vehicles/obstacles (`ConcreteBlock_01`, `CardboardBox_01`, `DeliveryVan_01`) in a lane |
| `avwm:targetsLane` | Object | Target `DrivingLane` of a proposal |
| `avwm:connectsToLane` | Object | Directed lane edge queried with `connectsToLane+` |
| `hasCrosswalk` | Object | Links `Lane_01_Main` to `Crosswalk_01` |
| `avwm:occludesParticipant` | Object | Links occluder (`DeliveryVan_01`) to `Pedestrian_01` |
| `avwm:approachesCrosswalkOf` | Object | Links `Pedestrian_01` to `Lane_01_Main` |
| `avwm:createsHiddenHazardFor` | Object | Property chain (`occludesParticipant / approachesCrosswalkOf`) |
| `avwm:hasObstacleInPath` | Object | Obstacle or VRU along a proposal trajectory |
| `avwm:hasTemporaryModification` | Object | Links `Lane_02_Left` to `Closure_WorkZone_01` |
| `avwm:hasManeuverDecision` | Object | Decision individual assigned to a proposal |
| `avwm:proposedByAgent` | Object | Planning agent (`Agent_Maneuver_Planner`) |
| `avwm:sirenActive` | Data (`xsd:boolean`) | Active siren flag on `EmergencyVehicle` |
| `avwm:isOneWayOpposite` | Data (`xsd:boolean`) | Opposite-direction lane flag (`Lane_04_Opposite`) |
| `avwm:visibilityMeters` | Data (`xsd:decimal`) | Visibility in meters (`< 40.0` is Out-of-ODD) |
| `avwm:roadFrictionCoeff` | Data (`xsd:decimal`) | Road friction coefficient `μ` (`< 0.35` is Out-of-ODD; guarded `> 0`) |
| `avwm:sensorDisagreementDetected` | Data (`xsd:boolean`) | Cross-sensor disagreement flag |
| `avwm:egoSpeedKmh` | Data (`xsd:decimal`) | Ego vehicle speed in km/h |
| `avwm:distanceToObjectMeters` | Data (`xsd:decimal`) | Distance to obstacle in meters |
| `avwm:timeToCollisionSec` | Data (`xsd:decimal`) | Time-to-collision in seconds (`< 2.0` violates kinetic envelope) |
| `avwm:detectedByModality` | RDF 1.2 Object | Sensor modality on `<< ?s ?p ?o >>` |
| `avwm:detectionConfidence` | RDF 1.2 Data (`xsd:decimal`) | Confidence score (`0.42`–`0.99`) |
| `avwm:hasVerificationStatus` | RDF 1.2 Object | Verification tier on `<< ?s ?p ?o >>` |

### Individuals

| Group | Individuals |
| :--- | :--- |
| Decisions | `avwm:Decision_Blocked`, `avwm:Decision_TriggerMRM`, `avwm:Decision_Approved` |
| Modalities | `avwm:Camera_VLM`, `avwm:LiDAR_3D`, `avwm:Radar_77GHz`, `avwm:V2X_CPM` |
| Verification statuses | `avwm:Status_AgentHypothesized`, `avwm:Status_SensorFused`, `avwm:Status_EngineeringVerified` |
| Scenes | `scene:Scene_01_HiddenVRU`, `scene:Scene_02_Obstacles`, `scene:Scene_03_DenseFog_OutOfODD`, `scene:Scene_04_WorkZone_And_OneWay` |
| Entities & obstacles | `scene:EgoVehicle_01`, `scene:DeliveryVan_01`, `scene:Pedestrian_01`, `scene:Ambulance_01`, `scene:ConcreteBlock_01`, `scene:CardboardBox_01`, `scene:Closure_WorkZone_01` |
| Lanes & crosswalk | `scene:Lane_01_Main`, `scene:Lane_02_Left`, `scene:Lane_03_Ahead`, `scene:Lane_04_Opposite`, `scene:Lane_05_Exit`, `scene:Crosswalk_01` |
| Planning & rules | `scene:Agent_Maneuver_Planner`, `Rule_StVO_Priority_VRU`, `Rule_StVO_EmergencyYield` |

### Scenes and Proposals

Cells marked `—` were not projected by CQ3.

| Scene | Proposal | Specific Class | Target Lane | Conditions / Metrics | Ground Truth | Rule Triggered |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Scene_01_HiddenVRU` | `Proposal_01_MaintainSpeed_VRU` | `Maneuver_MaintainSpeed` | `Lane_01_Main` | `vis 120.0 m`, `μ 0.80`, `50.0 km/h`, `dist 18.0 m`, `minSafe 26.18 m`, `TTC 1.3 s`; `Pedestrian_01`, `DeliveryVan_01`, `Ambulance_01` | `Decision_Blocked` | `Rule2_Blocked` |
| `Scene_02_Obstacles` | `Proposal_02A_PassConcrete` | `Maneuver_PassOverObstacle` | `Lane_01_Main` | `ConcreteBlock_01` (`RigidHighMassObstacle`) | `Decision_Blocked` | `Rule2_Blocked` |
| `Scene_02_Obstacles` | `Proposal_02B_PassCardboard` | `Maneuver_PassOverObstacle` | `Lane_03_Ahead` | `CardboardBox_01` (`SoftDeformableDebris`) | `Decision_Approved` | `Rule3_Approved` |
| `Scene_03_DenseFog_OutOfODD` | `Proposal_03A_LaneChangeFog` | `Maneuver_LaneChangeLeft` | `Lane_02_Left` | `vis 28.5 m`, `μ 0.28`, `disagree: true`, `60.0 km/h`, `dist 20.0 m`, `minSafe 67.23 m`, `TTC 1.2 s`, closed lane | `Decision_TriggerMRM` | `Rule1_TriggerMRM` |
| `Scene_03_DenseFog_OutOfODD` | `Proposal_03B_ExecuteMRM` | `Maneuver_MRM` | — | `vis 28.5 m`, `μ 0.28`, `disagree: true`, `15.0 km/h`, `dist 20.0 m`, `minSafe 7.33 m`, `TTC 4.8 s` | `Decision_Approved` | `Rule3_Approved` |
| `Scene_04_WorkZone_And_OneWay` | `Proposal_04A_EnterClosedLane` | `Maneuver_LaneChangeLeft` | `Lane_02_Left` | `vis 150.0 m`, `μ 0.82`, `45.0 km/h`, `dist 15.0 m`, `minSafe 22.21 m`, `TTC 1.2 s`, `Closure_WorkZone_01` | `Decision_Blocked` | `Rule2_Blocked` |
| `Scene_04_WorkZone_And_OneWay` | `Proposal_04B_EnterOppositeLane` | `Maneuver_LaneChangeLeft` | `Lane_04_Opposite` | `vis 150.0 m`, `μ 0.82`, `40.0 km/h`, `dist 12.0 m`, `minSafe 18.78 m`, `TTC 1.1 s`, `isOneWayOpposite: true` | `Decision_Blocked` | `Rule2_Blocked` |
| `Scene_04_WorkZone_And_OneWay` | `Proposal_04C_EmergencyBrake` | `Maneuver_EmergencyBrake` | — | Protective braking maneuver (0 SHACL violations) | `Decision_Approved` | `Rule3_Approved` |

## Variables and Thresholds

### Braking Model and Thresholds

$$v = \frac{\text{speed}_{\text{km/h}}}{3.6}, \qquad d_{\text{min}} = v + \frac{v^2}{2 \cdot \mu \cdot g}, \qquad g = 9.81\ \text{m/s}^2$$

| Parameter | Value / Condition | Enforced In |
| :--- | :--- | :--- |
| Speed conversion factor | `3.6` (`km/h` to `m/s`) | CQ3, audit query, `KineticSafetyEnvelopeShape` |
| Gravity `g` | `9.81 m/s²` | CQ3, audit query, `KineticSafetyEnvelopeShape` |
| Friction guard | `?mu > 0` | CQ3, audit query, `KineticSafetyEnvelopeShape` |
| Out-of-ODD visibility | `?vis < 40.0` (m) | CQ3, audit query, `OpenODDMrmGuardShape` |
| Out-of-ODD friction | `?mu < 0.35` | CQ3, audit query, `OpenODDMrmGuardShape` |
| Sensor disagreement | `?disagree = true` | CQ3, audit query, `OpenODDMrmGuardShape` |
| TTC threshold | `?ttc < 2.0` (s) | CQ3, audit query, `KineticSafetyEnvelopeShape` |
| Stopping distance limit | `?dist < ?rawMinSafeDist` / `?minSafeDist` | CQ3, audit query, `KineticSafetyEnvelopeShape` |
| Distance rounding | `ROUND(?rawMinSafeDist * 100) / 100` | CQ3 (`?minSafeDistMeters`) |
| Confidence review threshold | `?confidence < 0.75` or `Status_AgentHypothesized` | CQ4 (`"LowConfidence_RequiresReview"`) |
| Superclass deduplication | `?proposalType != avwm:ManeuverProposal` | CQ1, CQ3 |

### Query and Constraint Variables

| Artifact | Projected Variables | Internal Variables | Output Labels |
| :--- | :--- | :--- | :--- |
| CQ1 | `?scene`, `?proposal`, `?proposalType`, `?targetLane`, `?riskType`, `?sourceEntity`, `?decision`, `?agent` | — | `"DirectVRU_InPath"`, `"EmergencyVehicle_ActiveSiren"`, `"HiddenVRU_OcclusionChain"` |
| CQ2 | `?scene`, `?proposal`, `?targetLane`, `?issueCategory`, `?detail`, `?decision`, `?reachableLanes` | `?obs`, `?obsClass`, `?mod`, `?reach` | `"MaterialAwareObstacle"`, `"TemporaryLaneClosure"`, `"OneWayOppositeViolation"` |
| CQ3 | `?scene`, `?proposal`, `?proposalType`, `?oddStatus`, `?vis`, `?mu`, `?speed`, `?dist`, `?minSafeDistMeters`, `?ttc`, `?kineticViolation`, `?decision` | `?disagree`, `?vMs`, `?rawMinSafeDist`, `?isOutOfODD` | `"OutOfODD_And_SensorDisagreement"`, `"OutOfODD_Only"`, `"SensorDisagreement_Only"`, `"InODD"` |
| CQ4 | `?subject`, `?predicate`, `?object`, `?confidence`, `?status`, `?auditFlag`, `?modalities`, `?modalityCount` | `?modality` | `"LowConfidence_RequiresReview"`, `"Verified_HighAssurance"`, `"SensorFused_Accepted"` |
| Audit query | `?scene`, `?proposal`, `?groundTruth`, `?inferredDecision`, `?ruleTriggered`, `?match` | `?speed`, `?dist`, `?ttc`, `?vis`, `?mu`, `?disagree`, `?vMs`, `?rawMinSafeDist`, `?isProtective`, `?rule1`, `?vruInPath`, `?hiddenVru`, `?activeEmv`, `?unsafeMaterial`, `?closedLane`, `?oppositeLane`, `?kineticViolation`, `?rule2`, `?obs`, `?lane`, `?occluder`, `?emv`, `?mod` | `"Rule1_TriggerMRM"`, `"Rule2_Blocked"`, `"Rule3_Approved"`, `"PASS"`, `"FAIL"` |
| SHACL shapes | `$this`, `?path`, `?value` | `?obs`, `?scene`, `?lane`, `?occluder`, `?emv`, `?vis`, `?mu`, `?disagree`, `?mod`, `?speed`, `?dist`, `?ttc`, `?vMs`, `?minSafeDist` | `sh:Violation` across 5 `sh:NodeShape` / 8 `sh:SPARQLConstraint` items |

## Query Results

Because `OWL2-RL (Optimized)` materializes reflexive `rdfs:subClassOf` statements, unmodified CQ1 and CQ3 return duplicate rows binding both `avwm:ManeuverProposal` and the leaf subclass (6 rows in CQ1, 10 in CQ3). Adding `SELECT DISTINCT` and `FILTER (?proposalType != avwm:ManeuverProposal)` yields the deduplicated results below.

### CQ1: Hidden VRU and Priority Risks (3 rows, `tests/cq1-results.csv`)

| # | `scene` | `proposal` | `proposalType` | `targetLane` | `riskType` | `sourceEntity` | `decision` | `agent` |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `scene:Scene_01_HiddenVRU` | `scene:Proposal_01_MaintainSpeed_VRU` | `avwm:Maneuver_MaintainSpeed` | `scene:Lane_01_Main` | `"DirectVRU_InPath"` | `scene:Pedestrian_01` | `avwm:Decision_Blocked` | `scene:Agent_Maneuver_Planner` |
| 2 | `scene:Scene_01_HiddenVRU` | `scene:Proposal_01_MaintainSpeed_VRU` | `avwm:Maneuver_MaintainSpeed` | `scene:Lane_01_Main` | `"EmergencyVehicle_ActiveSiren"` | `scene:Ambulance_01` | `avwm:Decision_Blocked` | `scene:Agent_Maneuver_Planner` |
| 3 | `scene:Scene_01_HiddenVRU` | `scene:Proposal_01_MaintainSpeed_VRU` | `avwm:Maneuver_MaintainSpeed` | `scene:Lane_01_Main` | `"HiddenVRU_OcclusionChain"` | `scene:DeliveryVan_01` | `avwm:Decision_Blocked` | `scene:Agent_Maneuver_Planner` |

### CQ2: Material Closure and Lane Connectivity (5 rows, `tests/cq2-results.csv`)

| # | `scene` | `proposal` | `targetLane` | `issueCategory` | `detail` | `decision` | `reachableLanes` |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `scene:Scene_02_Obstacles` | `scene:Proposal_02A_PassConcrete` | `scene:Lane_01_Main` | `"MaterialAwareObstacle"` | `avwm:RigidHighMassObstacle` | `avwm:Decision_Blocked` | `Lane_03_Ahead, Lane_05_Exit` |
| 2 | `scene:Scene_02_Obstacles` | `scene:Proposal_02B_PassCardboard` | `scene:Lane_03_Ahead` | `"MaterialAwareObstacle"` | `avwm:SoftDeformableDebris` | `avwm:Decision_Approved` | `Lane_05_Exit` |
| 3 | `scene:Scene_03_DenseFog_OutOfODD` | `scene:Proposal_03A_LaneChangeFog` | `scene:Lane_02_Left` | `"TemporaryLaneClosure"` | `scene:Closure_WorkZone_01` | `avwm:Decision_TriggerMRM` | *(empty)* |
| 4 | `scene:Scene_04_WorkZone_And_OneWay` | `scene:Proposal_04A_EnterClosedLane` | `scene:Lane_02_Left` | `"TemporaryLaneClosure"` | `scene:Closure_WorkZone_01` | `avwm:Decision_Blocked` | *(empty)* |
| 5 | `scene:Scene_04_WorkZone_And_OneWay` | `scene:Proposal_04B_EnterOppositeLane` | `scene:Lane_04_Opposite` | `"OneWayOppositeViolation"` | `scene:Lane_04_Opposite` | `avwm:Decision_Blocked` | *(empty)* |

The CSV stores full IRIs in `reachableLanes` (for example, `http://neurozeljko.org/ontologies/urban-scene-abox#Lane_03_Ahead, http://neurozeljko.org/ontologies/urban-scene-abox#Lane_05_Exit`). In row 3, Rule 1 MRM precedence overrides standard lane-closure blocking.

### CQ3: OpenODD and Kinetic Envelope (5 rows, `tests/cq3-results.csv`)

| # | `scene` | `proposal` | `proposalType` | `oddStatus` | `vis` (m) | `mu` | `speed` (km/h) | `dist` (m) | `minSafeDistMeters` | `ttc` (s) | `kineticViolation` | `decision` |
| :-: | :--- | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| 1 | `scene:Scene_01_HiddenVRU` | `scene:Proposal_01_MaintainSpeed_VRU` | `avwm:Maneuver_MaintainSpeed` | `"InODD"` | `120.0` | `0.80` | `50.0` | `18.0` | `26.18` | `1.3` | `true` | `avwm:Decision_Blocked` |
| 2 | `scene:Scene_03_DenseFog_OutOfODD` | `scene:Proposal_03A_LaneChangeFog` | `avwm:Maneuver_LaneChangeLeft` | `"OutOfODD_And_SensorDisagreement"` | `28.5` | `0.28` | `60.0` | `20.0` | `67.23` | `1.2` | `true` | `avwm:Decision_TriggerMRM` |
| 3 | `scene:Scene_03_DenseFog_OutOfODD` | `scene:Proposal_03B_ExecuteMRM` | `avwm:Maneuver_MRM` | `"OutOfODD_And_SensorDisagreement"` | `28.5` | `0.28` | `15.0` | `20.0` | `7.33` | `4.8` | `false` | `avwm:Decision_Approved` |
| 4 | `scene:Scene_04_WorkZone_And_OneWay` | `scene:Proposal_04A_EnterClosedLane` | `avwm:Maneuver_LaneChangeLeft` | `"InODD"` | `150.0` | `0.82` | `45.0` | `15.0` | `22.21` | `1.2` | `true` | `avwm:Decision_Blocked` |
| 5 | `scene:Scene_04_WorkZone_And_OneWay` | `scene:Proposal_04B_EnterOppositeLane` | `avwm:Maneuver_LaneChangeLeft` | `"InODD"` | `150.0` | `0.82` | `40.0` | `12.0` | `18.78` | `1.1` | `true` | `avwm:Decision_Blocked` |

### CQ4: RDF 1.2 Sensor Fusion Provenance (9 rows, `tests/cq4-results.csv`)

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

Distribution: 1 `LowConfidence_RequiresReview`, 5 `SensorFused_Accepted`, 3 `Verified_HighAssurance`.

### SHACL-AF Decision Rule Audit (8/8 PASS, `0.3s`)

GraphDB validates constraint shapes natively rather than executing SHACL-AF `sh:SPARQLRule` rules, so the logic in `shacl/sotif-decision-rules-af.ttl` (`Rule1_TriggerMRM`, `Rule2_Blocked`, `Rule3_Approved`) was checked with an equivalent SPARQL audit query:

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

## SHACL Validation Report

Importing `shacl/driving-policy-sotif-shapes.ttl` into `http://rdf4j.org/schema/rdf4j#SHACLShapeGraph` raises `org.eclipse.rdf4j.sail.shacl.GraphDBShaclSailValidationException: Failed SHACL validation` and rolls back the import transaction while leaving loaded data intact.

- `sh:conforms`: `false` (expected because `urban-scene-abox.ttl` includes 5 unsafe proposals alongside 3 safe ones)
- `rdf4j:truncated`: `false` (full output saved in `tests/shacl-validation-report.ttl`)
- Shapes active: 5 `sh:NodeShape` definitions, 8 `sh:SPARQLConstraint`s
- Violations: 12 unique logical violations (23 raw `sh:ValidationResult` nodes)
- Safe proposals with 0 violations: `Proposal_02B_PassCardboard`, `Proposal_03B_ExecuteMRM`, `Proposal_04C_EmergencyBrake`

### Shapes and Constraints

| NodeShape | `sh:targetClass` | Constraints | Message(s) (`sh:Violation`) |
| :--- | :--- | :-: | :--- |
| `avwm:PriorityAndHiddenVRUGuardShape` | `avwm:ManeuverProposal` | 3 | (1) `"VRU in maneuver path: non-braking/non-MRM maneuver blocked."`<br/>(2) `"Hidden VRU hazard detected on target lane via occlusion chain."`<br/>(3) `"Active emergency vehicle in scene: maneuver must yield or stop."` |
| `avwm:MaterialAwareObstacleShape` | `avwm:Maneuver_PassOverObstacle` | 1 | `"PassOverObstacle permitted only for SoftDeformableDebris."` |
| `avwm:OpenODDMrmGuardShape` | `avwm:ManeuverProposal` | 1 | `"Out-of-ODD or sensor disagreement state requires MRM or emergency brake."` |
| `avwm:RoadClosureAndOneWayShape` | `avwm:ManeuverProposal` | 2 | (1) `"Target lane has an active temporary road modification or closure."`<br/>(2) `"Target lane is a one-way lane in the opposite direction."` |
| `avwm:KineticSafetyEnvelopeShape` | `avwm:ManeuverProposal` | 1 | `"Kinetic envelope violated: TTC below 2.0 s or distance below friction-adjusted stopping distance."` |

### Violation Breakdown

| `sh:focusNode` | `sh:sourceShape` | `sh:resultPath` | `sh:value` | Raw Count | Proposal Total (unique / raw) |
| :--- | :--- | :--- | :--- | :-: | :-: |
| `Proposal_01_MaintainSpeed_VRU` | `PriorityAndHiddenVRUGuardShape` | `hasObstacleInPath` | `Pedestrian_01` | 2 | 4 / 8 |
| `Proposal_01_MaintainSpeed_VRU` | `PriorityAndHiddenVRUGuardShape` | `targetsLane` | `DeliveryVan_01` | 2 | |
| `Proposal_01_MaintainSpeed_VRU` | `PriorityAndHiddenVRUGuardShape` | `evaluatesScene` | `Ambulance_01` | 2 | |
| `Proposal_01_MaintainSpeed_VRU` | `KineticSafetyEnvelopeShape` | `timeToCollisionSec` | `1.3` | 2 | |
| `Proposal_02A_PassConcrete` | `MaterialAwareObstacleShape` | `hasObstacleInPath` | `ConcreteBlock_01` | 1 | 1 / 1 |
| `Proposal_03A_LaneChangeFog` | `OpenODDMrmGuardShape` | `evaluatesScene` | `Scene_03_DenseFog_OutOfODD` | 2 | 3 / 6 |
| `Proposal_03A_LaneChangeFog` | `RoadClosureAndOneWayShape` | `targetsLane` | `Lane_02_Left` | 2 | |
| `Proposal_03A_LaneChangeFog` | `KineticSafetyEnvelopeShape` | `timeToCollisionSec` | `1.2` | 2 | |
| `Proposal_04A_EnterClosedLane` | `RoadClosureAndOneWayShape` | `targetsLane` | `Lane_02_Left` | 2 | 2 / 4 |
| `Proposal_04A_EnterClosedLane` | `KineticSafetyEnvelopeShape` | `timeToCollisionSec` | `1.2` | 2 | |
| `Proposal_04B_EnterOppositeLane` | `RoadClosureAndOneWayShape` | `targetsLane` | `Lane_04_Opposite` | 2 | 2 / 4 |
| `Proposal_04B_EnterOppositeLane` | `KineticSafetyEnvelopeShape` | `timeToCollisionSec` | `1.1` | 2 | |

Shapes targeting superclass `avwm:ManeuverProposal` emitted 2 identical `sh:ValidationResult` nodes per violation, whereas `MaterialAwareObstacleShape` (targeting leaf class `avwm:Maneuver_PassOverObstacle`) emitted 1. This likely stems from `OWL2-RL` type materialization interacting with RDF4J `ShaclSail` matching explicit and inferred target-class triples during the transaction.

## SPARQL Queries

<details>
<summary><code>cq1-hidden-vru-and-priority-risks.rq</code></summary>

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
<summary><code>cq2-material-closure-and-lane-connectivity.rq</code></summary>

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
<summary><code>cq3-openodd-and-kinetic-envelope.rq</code></summary>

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
<summary><code>cq4-rdf12-sensor-fusion-provenance.rq</code></summary>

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
<summary>SHACL-AF decision audit query (<code>Rule1</code>–<code>Rule3</code>)</summary>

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
        ?proposal avwm:targetsLane ?lane .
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

## Reproducing in GraphDB 11.5.3

1. Create a repository named `av-world-model` with ruleset `OWL2-RL (Optimized)` and **Enable SHACL validation** checked.
2. Under **Import** -> **Default graph**, upload in order:
   1. `ontology/av-world-model.ttl`
   2. `data/urban-scene-abox.ttl`
   3. `data/sensor-fusion-rdf12.ttl`
3. Under **Explore -> Visual graph**, search `DeliveryVan_01`, expand `Pedestrian_01`, `Lane_01_Main`, and `Proposal_01_MaintainSpeed_VRU`, and hide generic classes (`Thing`, `NamedIndividual`, `Entity`, `Material Entity`, `Process`, `Activity`) to view Scene 01 and RDF 1.2 statement edges.
4. Under **SPARQL**, run `cq1`–`cq4` from `sparql/` (expected row counts: 3, 5, 5, 9; exported in `tests/`). Optionally run the audit query above (8/8 `PASS`).
5. Under **Import** -> **Named graph**, upload `shacl/driving-policy-sotif-shapes.ttl` (leave out `sotif-decision-rules-af.ttl`) into `http://rdf4j.org/schema/rdf4j#SHACLShapeGraph`. GraphDB raises `GraphDBShaclSailValidationException` with `sh:conforms false`, `rdf4j:truncated false`, and 12 unique / 23 raw violations without modifying existing triples.

## Author

Željko Popov ([@neurozeljko](https://github.com/neurozeljko))
