# Production Traceability Ontology

> **Language note:** This is the English version of the documentation. The Italian version is available in the file "Readme_ITA.md".

## 1. Domain

This ontology represents the domain of **discrete manufacturing**, with particular attention to material traceability and batch genealogy within a production plant.

The model connects the physical and organizational structure of the plant, production master data, and production execution events. In particular, it represents plants, departments, work centers, and machines; materials and their batches; bills of materials and routings; production orders and confirmations; operators, suppliers, goods receipts, batch consumption, scrap, and production criticalities.

The level of detail is intended to support the reconstruction of a batch’s production history, from the receipt of raw materials to the production of semifinished and finished products.

## 2. Purpose and Use Cases

The purpose of the ontology is to provide a shared and queryable semantic model for applications supporting **production traceability and batch genealogy**.

In particular, the model is intended to support the following use cases:

- identifying the origin of a raw-material batch by linking it to its supplier and goods receipt;
- identifying the batches consumed to produce a specific semifinished-product or finished-product batch;
- tracing production outputs back to the production orders and confirmations that generated them;
- retrieving the operators, dates, good quantities, scrap quantities, scrap reasons, and production criticalities recorded during production;
- linking a production order to the bill of materials and routing used during execution;
- identifying the work centers, machines, and equipment potentially involved in production;
- retrieving the technical documentation associated with a routing.

The ontology is designed as a foundation for production traceability, querying, analysis, and data-integration applications. It does not represent the implementation of a specific Enterprise Resource Planning, Manufacturing Execution, or production management system.

## 3. Ontology Scope

The ontology covers five main areas.

### 3.1 Plant Structure

The ontology represents the hierarchical production structure composed of:

- plants;
- departments;
- work centers;
- machines;
- equipment required by work centers;
- machine automation levels.

### 3.2 Materials, Batches, and Procurement

The ontology represents:

- raw materials, semifinished products, and finished products;
- the base unit of measure and product category of a material;
- supplier batches and internal production batches;
- suppliers of raw materials and machines;
- goods receipts, including the supplier, material, batch, received quantity, and receipt date.

### 3.3 Production Master Data

The ontology represents:

- the master bill of materials associated with a material;
- the components included in a bill of materials;
- the master routing associated with a material;
- the operations included in a routing;
- the work center in which each operation is expected to be performed;
- the technical documentation associated with a routing.

### 3.4 Production Execution

The ontology represents:

- production orders;
- the material and batch produced by each production order;
- the status, start date, and finish date of a production order;
- the execution bill of materials and routing associated with an order;
- the derivation of execution bills of materials and routings from their corresponding master versions;
- production confirmations recorded against an order;
- the operator and date associated with a production confirmation;
- good and scrap quantities;
- scrap reasons;
- batches consumed during production;
- production criticalities, including their reason and severity.

### 3.5 Traceability and Batch Genealogy

The ontology supports the reconstruction of relationships between:

- a received batch, its goods receipt, and its supplier;
- a consumed batch and the production confirmation in which it was consumed;
- a production confirmation and its production order;
- a production order and the batch it produced;
- a batch and its corresponding material;
- finished products, semifinished products, and raw materials across multiple production levels.

Batch genealogy is therefore reconstructed through the following path:

**produced batch → production order → production confirmations → consumed batches**

By applying this path recursively, it is possible to trace a finished-product batch back through the semifinished-product batches and, ultimately, to the raw-material batches received from suppliers.

## 4. Intended Users and Stakeholders

The ontology is primarily intended for:

- developers of production traceability and manufacturing analytics applications;
- data engineers and knowledge engineers integrating data from production systems;
- process analysts and production specialists querying batch genealogy;
- quality specialists investigating batch consumption, scrap, and production criticalities;
- ontology maintainers responsible for extending the model or adapting it to additional use cases.

Labels, comments, and descriptions are provided in both English and Italian to make the ontology understandable and reusable in multilingual environments.

## 5. Modeling Assumptions and Simplifications

To keep the model sufficiently lightweight for the selected use cases, the following modeling assumptions and simplifications have been adopted:

- production confirmations are recorded at production-order level rather than at individual operation level;
- each production order produces exactly one production batch;
- each batch belongs to exactly one material;
- each work center belongs to one department, and each department belongs to one plant;
- bills of materials and routings are represented using the same classes for both their master and execution versions;
- the master version is associated with a material, while the execution version is associated with a production order;
- the `isDerivedFrom` property links an execution version to its corresponding master version;
- material consumption is represented as a relationship between a production confirmation and its consumed batches;
- the quantity consumed from each batch is not represented;
- bill-of-material components are represented without quantities, item positions, validity periods, or component-specific units of measure;
- received, produced, and scrapped quantities are expressed in the base unit of measure of the corresponding material;
- machines associated with work centers represent the machines potentially available for the planned operations, not necessarily the machines actually used;
- each production confirmation may have at most one scrap reason and one production criticality; different scrap reasons or criticalities require separate confirmations.

These assumptions are deliberate modeling decisions and should not be interpreted as general statements about the behavior of all manufacturing systems.

## 6. Out of Scope

The current version of the ontology does not represent:

- production planning and order scheduling;
- Material Requirements Planning and procurement proposals;
- component quantities in bills of materials;
- quantities consumed from individual batches;
- inventory levels and warehouse movements other than goods receipts;
- physical warehouse locations;
- traceability of individual units through serial numbers;
- production confirmations and material consumption at individual operation level;
- setup, processing, waiting, or transportation times;
- the explicit sequence of routing operations;
- versions, alternatives, and validity periods of bills of materials and routings;
- the assignment of a specific machine to a production confirmation;
- machine maintenance, availability, and operational status;
- quality inspections, measured characteristics, and inspection results;
- production costs;
- personnel management, shifts, operator skills, and authorizations;
- purchase orders, supplier contracts, and commercial terms;
- distribution logistics following the production of a finished product.

These elements may be introduced in future versions if they are required to answer additional competency questions.

## 7. Competency Questions

The competency questions used to define and validate the scope of the ontology are collected in the `Competency_questions_EN.csv` file.

For each competency question, the file includes:

- a unique identifier;
- the relevant thematic area;
- the question expressed in natural language;
- the conceptual path through the model;
- a sample SPARQL query that verifies the ontology’s ability to answer the question using the sample data.

The following placeholders are used in the competency questions:

- **L** = batch;
- **O** = production order;
- **M** = material;
- **C** = routing;
- **D** = department;
- **X** = machine;
- **G** = day.

The following abbreviations are also used:

- **FG** = finished product;
- **SFG** = semifinished product;
- **RM** = raw material.

## 8. Namespace and Language Policy

Ontology entities use **English, ASCII-only identifiers** to ensure consistency across the ontology, sample data, validation rules, and SPARQL queries, and to avoid encoding-related issues across different tools.

Human-readable names and definitions are provided in both Italian and English through multilingual `rdfs:label` and `rdfs:comment` annotations.

The ontology uses the following namespace:

`https://example.org/production-traceability/`

The `example.org` domain is intentionally used as a placeholder because this project is a case study. The resulting IRIs serve as consistent identifiers within the ontology and its related files, but they are not intended to resolve to web resources.

Anyone reusing or publishing the ontology in another context should replace this namespace with a stable, controlled, and preferably resolvable IRI. If the project evolves into an ontology intended for broader reuse, a permanent namespace will be selected.

## 9. Files Available in the Repository

The repository contains the ontology files, sample data, and documentation used to define and validate its scope.

| File | Description |
|---|---|
| `README_IT.md` | Italian documentation for the ontology, including its domain, purpose, scope, modeling assumptions, and a description of the main concepts. |
| `Batches.ttl` | OWL ontology representing batch and production traceability. |
| `Batches_data.ttl` | Fictitious sample data used to populate and validate the ontology. |
| `Batches_shapes.ttl` | SHACL shapes for validating data against the constraints and integrity rules defined for the ontology. |
| `Competency_questions_IT.csv` | Competency questions in Italian, including their paths through the model and the corresponding SPARQL queries. |
| `Competency_questions_EN.csv` | Competency questions in English, including their paths through the model and the corresponding SPARQL queries. |
| `Design_Decision_Record_IT.md` | Italian Design Decision Record documenting the context, alternatives considered, modeling decisions, and their consequences. |
| `Design_Decision_Record_EN.md` | English Design Decision Record documenting the context, alternatives considered, modeling decisions, and their consequences. |