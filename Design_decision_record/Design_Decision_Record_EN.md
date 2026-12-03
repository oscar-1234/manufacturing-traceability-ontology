# Design Decision Record: Production Traceability Ontology

This document records the design decisions that shaped the ontology (version 1.0), the sample data, and the validation rules. For each decision, it describes the context, the alternatives considered, the decision taken, and its consequences.

---

## Table of Contents

| ID | Decision | Status |
|---|---|---|
| DDR-01 | Scope of version 1: traceability and batch genealogy | Decided |
| DDR-02 | Ontology built from scratch, without initial reuse of standards | Decided |
| DDR-03 | Schema and data stored in separate files | Decided |
| DDR-04 | Language, identifiers, and IRIs | Decided |
| DDR-05 | OWL for modeling, SHACL for validation | Decided |
| DDR-06 | Plant structure represented as individuals with parent-child relationships | Decided |
| DDR-07 | Material master data distinguished from batches | Decided |
| DDR-08 | One production order produces one batch | Decided |
| DDR-09 | Goods receipt represented as an event identifying the actual supplier | Decided |
| DDR-10 | Supplier roles represented as defined classes | Decided |
| DDR-11 | Unit of measure assigned to the material | Decided |
| DDR-12 | Production confirmations represented as events, not order properties | Decided |
| DDR-13 | Confirmations recorded at order level, not operation level | Decided |
| DDR-14 | Scrap, criticalities, and operators associated with the confirmation | Decided |
| DDR-15 | Consumption recorded by batch, without quantities | Decided |
| DDR-16 | Bills of materials and routings: lightweight master and execution model | Decided |
| DDR-17 | The order department is derived from the routing | Decided |
| DDR-18 | Controlled-list values represented as individuals | Decided |
| DDR-19 | General domains and ranges, with type rules on subclasses | Decided |

---

## Scope and Method

### DDR-01: Scope of Version 1: Traceability and Batch Genealogy

**Status:** Decided

**Context.** The initial objective was to create a digital twin of a production department. However, the collected competency questions mainly concerned traceability: who produced what, using which materials, and on which machines.

**Alternatives.** (a) Also include real-time machine status and sensor data. (b) Limit the model to traceability and batch genealogy.

**Decision.** Version 1 covers traceability. The following elements are out of scope: real-time status and sensors, the machine actually used and operation-level times, bill-of-material quantities and batch consumption quantities, machine purchasing and suppliers, machine types, plant types, physical locations, and the execution sequence of operations.

**Consequences.** The model is smaller, and every competency question has a verifiable answer. An extension will be required to evolve it into a true digital twin, including machine status and sensor events.

### DDR-02: Ontology Built from Scratch, Without Initial Reuse of Standards

**Status:** Decided

**Context.** Standards exist for the manufacturing domain. To gain a thorough understanding of the concepts, the model was implemented from scratch.

**Alternatives.** (a) Start from an existing standard and extend it. (b) Build the model from scratch and compare it with standards afterward.

**Decision.** Build the ontology from scratch as a learning choice, followed by a later comparison. The model currently neither reuses nor maps to standards such as SAREF4INMA for manufacturing, the ISA-95 equipment hierarchy, or PROV-O for derivation.

**Consequences.** The model is internally consistent and fully understood, but it is not currently interoperable with other models.

### DDR-03: Schema and Data Stored in Separate Files

**Status:** Decided

**Context.** The project requires reference individuals, such as statuses, units, and reasons, as well as individuals describing a sample plant, such as departments, machines, and orders.

**Alternatives.** (a) Store everything in one file. (b) Store only reference data in the ontology and place instance data in a separate file that imports the ontology.

**Decision.** Option (b). Reference values are stored in the ontology because they are few, stable, and have a shared meaning. Departments, work centers, machines, orders, and operators are stored in the data file.

**Consequences.** The ontology remains generic and reusable for any plant. Opening the data in Protégé requires the import to be resolved; the `catalog-v001.xml` file is provided for this purpose.

### DDR-04: Language, Identifiers, and IRIs

**Status:** Decided

**Context.** The project is a case study intended for public sharing with both Italian and international audiences. Every entity has an IRI that provides its identity and appears in the ontology, data, validation rules, and queries.

**Alternatives.** *Language:* (a) identifiers in Italian; (b) identifiers in English, with labels and definitions in both languages. *IRI:* (c) a stable, resolvable IRI; (d) the `example.org` placeholder domain reserved for documentation.

**Decision.** Use English, ASCII-only identifiers without accented characters, with `rdfs:label` and `rdfs:comment` annotations in Italian and English. Use the placeholder IRI namespace `https://example.org/production-traceability/`, intentionally retained because the project is a case study.

**Consequences.** Encoding issues across tools are avoided. The IRIs function as identifiers but are not resolvable through a web browser, as explicitly stated in the README. Anyone reusing the model must replace the prefix. If the project evolves into an ontology intended for broader reuse, a stable IRI will be selected.

### DDR-05: OWL for Modeling, SHACL for Validation

**Status:** Decided

**Context.** OWL applies the open-world assumption, under which missing information may exist elsewhere, and is designed for inference rather than data validation.

**Alternatives.** (a) Use only OWL, including cardinality constraints. (b) Use OWL to express meaning and SHACL to enforce data-quality rules.

**Decision.** Option (b). Business rules, such as non-negative quantities and the requirement for a scrap reason when scrap is recorded, are implemented as SHACL shapes, one shape per rule, with messages in Italian and English.

**Consequences.** Invalid data is reported through a readable validation report. The current rules cover production confirmations in `Batch_shapes.ttl`. **To be investigated:** rule R7, requiring a confirmation with a good quantity to consume at least one batch, is an assumption that must be confirmed against the real process.

---

## Plant Structure

### DDR-06: Plant Structure Represented as Individuals with Parent-Child Relationships

**Status:** Decided

**Context.** Plant, department, work center, and machine form a hierarchy in which each element belongs to one parent.

**Alternatives.** (a) Create subclasses for every department and work center. (b) Use generic classes (`Plant`, `Department`, `WorkCenter`, and `Machine`) with instances in the data, connected through the inverse-functional properties `hasDepartment`, `hasWorkCenter`, and `hasMachine`.

**Decision.** Option (b). A real department is an instance, not a type. The relationships are not transitive: moving from a machine to its plant requires property chaining in SPARQL.

**Consequences.** The model can represent any plant. The requirement that every machine belong to a work center is enforced through SHACL rather than OWL. Machine type and plant type, which would have required additional classification, remain out of scope as specified in DDR-01.

---

## Materials, Batches, and Suppliers

### DDR-07: Material Master Data Distinguished from Batches

**Status:** Decided

**Context.** “2 mm sheet metal” is a material master record, whereas a batch is a physical quantity identified by a batch number.

**Alternatives.** (a) Use a single concept. (b) Separate `Material` and `Batch`, linked through the functional property `isBatchOf`.

**Decision.** Option (b). Materials are specialized as raw materials, semifinished products, and finished products; batches are specialized as supplier batches and production batches. These types are disjoint. Supplier batches apply only to raw materials, while production batches apply only to semifinished and finished products; these rules are expressed as subclass restrictions.

**Consequences.** A type error becomes an inconsistency detectable by the reasoner. The model assumes that every material has only one material type.

### DDR-08: One Production Order Produces One Batch

**Status:** Decided

**Context.** The relationship between a production order and a batch determines the entire batch genealogy.

**Alternatives.** (a) Allow one order to produce multiple batches. (b) Use a one-to-one relationship.

**Decision.** Option (b), with `producesBatch` declared both functional and inverse functional.

**Consequences.** The model remains simple and the queries remain linear. Split batches and batches produced by multiple orders cannot be represented.

### DDR-09: Goods Receipt Represented as an Event Identifying the Actual Supplier

**Status:** Decided

**Context.** A supplier that *can* supply a material according to master data is different from the supplier that *actually supplied* a particular batch.

**Alternatives.** (a) Link the batch to the supplier recorded in master data. (b) Represent a `GoodsReceipt` event containing material, batch, supplier, date, and quantity.

**Decision.** Option (b), together with the `supplies` relationship representing a potential supplier.

**Consequences.** The path batch → goods receipt → supplier answers the question “Who supplied this batch?”

### DDR-10: Supplier Roles Represented as Defined Classes

**Status:** Decided

**Context.** A supplier may supply both machines and raw materials.

**Alternatives.** (a) Create two disjoint subclasses of `Supplier`. (b) Use one `Supplier` class and two classes *defined* through equivalence axioms: suppliers of at least one machine and suppliers of at least one raw material.

**Decision.** Option (b), without declaring the two role classes disjoint.

**Consequences.** The reasoner automatically classifies each supplier into one or both roles. The range of `hasSupplier` is `Supplier`, not an inferred role class.

### DDR-11: Unit of Measure Assigned to the Material

**Status:** Decided

**Context.** Pieces, kilograms, and meters depend on the material concerned.

**Alternatives.** (a) Associate a unit with every quantity. (b) Associate a base unit with the material and express quantities in that unit.

**Decision.** Option (b), using the functional property `hasBaseUnit` and `UnitOfMeasure` individuals as an open list.

**Consequences.** The unit is not repeated for every quantity. Unit conversions and quantities expressed in units other than the base unit are not supported.

---

## Production

### DDR-12: Production Confirmations Represented as Events, Not Order Properties

**Status:** Decided

**Context.** A production order may receive several partial confirmations, each with its own date, operator, and quantity. RDF assertions form a set: two confirmations of 10 pieces represented only as values attached to the same order would collapse into a single assertion.

**Alternatives.** (a) Store numerical properties directly on the order. (b) Create a `ProductionConfirmation` class with its own properties and link its instances to the order.

**Decision.** Option (b), with `hasConfirmation` declared inverse functional.

**Consequences.** Each confirmation retains its date, operator, and reasons. The total produced quantity is not stored and must be calculated using an aggregation.

### DDR-13: Confirmations Recorded at Order Level, Not Operation Level

**Status:** Decided

**Context.** Some systems record production against the order, while others record it against individual operations.

**Alternatives.** (a) Record confirmations by operation, including machine and processing times. (b) Record confirmations by order.

**Decision.** Option (b).

**Consequences.** “Machines involved” means the machines belonging to the work centers of the operations *planned* in the order routing, not necessarily the machines actually used. Operation-level times are not represented.

### DDR-14: Scrap, Criticalities, and Operators Associated with the Confirmation

**Status:** Decided

**Context.** Scrap and production criticalities are facts associated with a production confirmation.

**Alternatives.** (a) Create separate classes for scrap and criticalities. (b) Add properties to the confirmation for scrap quantity and reason, and for criticality severity and reason.

**Decision.** Option (b), with at most one criticality and one scrap reason per confirmation, represented through functional properties. Operators are not functional because multiple people may record the same confirmation. The person who reported an issue is treated as the operator associated with the confirmation.

**Consequences.** The model remains small. Two different defects affecting the same batch require two separate confirmations.

### DDR-15: Consumption Recorded by Batch, Without Quantities

**Status:** Decided

**Context.** Production systems record the material, quantity, and batch consumed. The traceability question “Which components were used?” asks what was consumed, not how much.

**Alternatives.** (a) Create a consumption-line class containing batch and quantity. (b) Use a `consumesBatch` relationship from the confirmation to the consumed batches.

**Decision.** Option (b).

**Consequences.** Batch genealogy and both backward and forward tracing, including through semifinished products, can be obtained using a single property. Quantities consumed from each batch are unavailable but may later be introduced through a consumption-line class.

### DDR-16: Bills of Materials and Routings: Lightweight Master and Execution Model

**Status:** Decided

**Context.** Bills of materials and routings exist at material level as master data and at order level as derived execution versions.

**Alternatives.** (a) Use separate classes for master and execution versions. (b) Use the same class, connecting master versions to the material through `hasMasterBillOfMaterial` and `hasMasterRouting`, execution versions to the order through `hasBillOfMaterial` and `hasRouting`, and the two levels through `isDerivedFrom`.

**Decision.** Option (b). `isDerivedFrom` has no domain or range because it is used for both bills of materials and routings.

**Consequences.** Only a few additional properties are required and no new classes are introduced. Bill-of-material quantities are not modeled. A multi-level bill of materials is traversed using `(hasMasterBillOfMaterial/hasComponent)+`.

### DDR-17: The Order Department Is Derived from the Routing

**Status:** Decided

**Context.** Answering “Who worked in a department on a given day?” requires linking an order to a department. The model assumes that an order belongs to one department.

**Alternatives.** (a) Add a direct order-to-department property. (b) Use the path order → routing → operation → work center → department.

**Decision.** Option (b), to avoid duplicating information.

**Consequences.** An order without a routing has no identifiable department.

---

## OWL Modeling

### DDR-18: Controlled-List Values Represented as Individuals

**Status:** Decided

**Context.** Statuses, severity levels, automation levels, categories, units, and reasons were initially modeled as subclasses.

**Alternatives.** (a) Use subclasses, requiring an individual for every use. (b) Use individuals of a class so that a single value such as “Open” can be shared by all open orders.

**Decision.** Option (b). Closed lists, including order status, severity, and automation level, contain individuals explicitly declared different from one another. Open lists, including category, unit of measure, scrap reason, and criticality reason, are not closed. Product categories remain generic, such as metal, plastic, and electronics.

**Consequences.** A value can change without changing an entity's type. A flat category list does not express a hierarchy; if one becomes necessary, the model should migrate to SKOS.

### DDR-19: General Domains and Ranges, with Type Rules on Subclasses

**Status:** Decided

**Context.** In OWL, domains and ranges are inference rules rather than validation constraints. Multiple classes declared as domains are combined using logical AND.

**Alternatives.** (a) Use narrow domains and ranges specific to each type. (b) Use general domains and ranges, such as `isBatchOf`: `Batch` → `Material`, and express type rules as subclass restrictions.

**Decision.** Option (b), with disjoint top-level classes, explicitly declared functional properties, including datatype properties, and dates represented as `xsd:dateTime`, using `00:00:00` when the time is unknown.

**Consequences.** Type errors become inconsistencies visible to the reasoner. Some properties, such as `isDerivedFrom`, remain without a domain and range and must be checked through SHACL.
