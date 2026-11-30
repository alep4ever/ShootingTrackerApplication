# Graph Report - src  (2026-11-26)

## Corpus Check
- Corpus is ~12,293 words - fits in a single context window. You may not need a graph.

## Summary
- 546 nodes · 1456 edges · 23 communities (8 shown, 15 thin omitted)
- Extraction: 86% EXTRACTED · 14% INFERRED · 0% AMBIGUOUS · INFERRED: 211 edges (avg confidence: 0.85)
- Token cost: 125,201 input · 0 output

## Community Hubs (Navigation)
- Profile & Skill Views
- Test Assertions
- BasketballStats Entity
- SamplePerson Entity
- SamplePerson Tests
- ProfileService Tests
- Profile Entity Tests
- MainLayout Navigation
- BasketballSession Domain
- SessionService Tests
- MasterDetail Grid View
- AbstractEntity Base
- Basketball Chart View
- SamplePersonService Tests
- Application Bootstrap
- Video Streaming Controller
- Vaadin Frontend Setup
- App Icon
- TrackerDetailView
- Startup Banner

## God Nodes (most connected - your core abstractions)
1. `SamplePerson` - 57 edges
2. `Skill` - 47 edges
3. `Profile` - 35 edges
4. `BasketballStats` - 27 edges
5. `MasterDetailView` - 27 edges
6. `BasketballSessionServiceTest` - 26 edges
7. `BasketballStatsServiceTest` - 21 edges
8. `SkillServiceTest` - 21 edges
9. `BasketballSession` - 20 edges
10. `SkillView` - 20 edges

## Surprising Connections (you probably didn't know these)
- `BasketballSessionServiceTest` --references--> `BasketballSessionRepository`  [EXTRACTED]
  test/java/com/example/application/services/BasketballSessionServiceTest.java → main/java/com/example/application/data/BasketballSessionRepository.java
- `ProfileTest` --references--> `Profile`  [EXTRACTED]
  test/java/com/example/application/data/ProfileTest.java → main/java/com/example/application/data/Profile.java
- `ProfileServiceTest` --references--> `Profile`  [EXTRACTED]
  test/java/com/example/application/services/ProfileServiceTest.java → main/java/com/example/application/data/Profile.java
- `ProfileServiceTest` --references--> `ProfileRepository`  [EXTRACTED]
  test/java/com/example/application/services/ProfileServiceTest.java → main/java/com/example/application/data/ProfileRepository.java
- `ProfileTest` --references--> `SamplePerson`  [EXTRACTED]
  test/java/com/example/application/data/ProfileTest.java → main/java/com/example/application/data/SamplePerson.java

## Import Cycles
- None detected.

## Communities (23 total, 15 thin omitted)

### Community 0 - "Profile & Skill Views"
Cohesion: 0.07
Nodes (9): Profile, ProfileRepository, Skill, SkillRepository, ProfileService, SkillService, SkillView, SkillTest (+1 more)

### Community 2 - "BasketballStats Entity"
Cohesion: 0.09
Nodes (5): BasketballStats, BasketballStatsRepository, BasketballStatsService, BasketballStatsTest, BasketballStatsServiceTest

### Community 3 - "SamplePerson Entity"
Cohesion: 0.09
Nodes (3): SamplePerson, SamplePersonRepository, SamplePersonService

### Community 4 - "SamplePerson Tests"
Cohesion: 0.13
Nodes (3): SamplePersonTest, HappyPath, UnhappyPath

### Community 5 - "ProfileService Tests"
Cohesion: 0.11
Nodes (3): ProfileServiceTest, HappyPath, UnhappyPath

### Community 8 - "BasketballSession Domain"
Cohesion: 0.14
Nodes (4): BasketballSession, BasketballSessionRepository, BasketballSessionService, BasketballSessionTest

### Community 17 - "Vaadin Frontend Setup"
Cohesion: 0.20
Nodes (10): application.properties, Frontend Development Bundle, jetty-maven-plugin, Vaadin, Vaadin Development Mode Docs, vaadin-maven-plugin, Vite Development Server, index.html (Vaadin app shell) (+2 more)

### Community 20 - "App Icon"
Cohesion: 0.67
Nodes (3): App Icon (Vaadin Logo), PWA / Favicon Icon Asset, Vaadin Framework Branding

## Knowledge Gaps
- **10 isolated node(s):** `Vite Development Server`, `application.properties`, `vaadin-maven-plugin`, `jetty-maven-plugin`, `Vaadin Development Mode Docs` (+5 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 98 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **15 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `SamplePerson` connect `SamplePerson Entity` to `Profile & Skill Views`, `Test Assertions`, `BasketballStats Entity`, `SamplePerson Tests`, `ProfileService Tests`, `MasterDetail Grid View`, `AbstractEntity Base`, `Basketball Chart View`, `SamplePersonService Tests`, `MasterDetail Form Logic`?**
  _High betweenness centrality (0.200) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `SamplePerson` (e.g. with `.gettersAndSetters()` and `.parameterizedConstructor_setsAllFields()`) actually correct?**
  _`SamplePerson` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Vite Development Server`, `application.properties`, `vaadin-maven-plugin` to the rest of the system?**
  _10 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Profile & Skill Views` be split into smaller, more focused modules?**
  _Cohesion score 0.07157894736842105 - nodes in this community are weakly interconnected._
- **Why does `Profile` connect `Profile & Skill Views` to `Test Assertions`, `SamplePerson Entity`, `ProfileService Tests`, `Profile Entity Tests`, `MasterDetail Grid View`, `AbstractEntity Base`, `Skill Upload View`?**
  _High betweenness centrality (0.097) - this node is a cross-community bridge._
- **Are the 9 inferred relationships involving `Skill` (e.g. with `.equals_differentIdIsNotEqual()` and `.equals_nullAndOtherTypesAreNotEqual()`) actually correct?**
  _`Skill` has 9 INFERRED edges - model-reasoned connections that need verification._
- **Should `Test Assertions` be split into smaller, more focused modules?**
  _Cohesion score 0.05201266395296246 - nodes in this community are weakly interconnected._