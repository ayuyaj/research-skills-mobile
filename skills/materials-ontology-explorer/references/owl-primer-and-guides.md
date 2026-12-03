# OWL Primer and Guides to CMSO and ASMO

The guides below explain the two ontologies. Where they simplify, the term tables (`cmso-terms.md`, `asmo-terms.md`) are authoritative; differences from the upstream narrative guides have been corrected here to match the tables.

## Part 1: OWL in brief

An **ontology** is a formal, machine-readable description of the concepts in a field and the relationships between them. In materials science it standardizes how materials, structures, properties and simulations are described so data can be shared consistently.

- **Class**: a category of things (`Material`, `Crystal Structure`, `Atom`). Classes form a hierarchy through `rdfs:subClassOf`: every crystalline material is a material, but not every material is crystalline.
- **Individual (instance)**: one specific thing belonging to a class, e.g. a particular FCC copper sample is an individual of `Atomic Scale Sample`.
- **Object property**: links two individuals. **Domain** = the subject's class; **range** = the object's class. `has material` (domain `Computational Sample`, range `Material`): a computational sample has a material.
- **Data property**: links an individual to a literal value (string, float, integer). `has space group number` (domain `Crystal Structure`, range integer): a crystal structure has a space group number from 1 to 230.
- **Annotations**: human-readable metadata: labels (`rdfs:label`), descriptions (`rdfs:comment`, `skos:definition`, IAO definition).
- **IRI**: the unique identifier of each class, property or individual, like a URL: `http://purls.helmholtz-metadaten.de/cmso/UnitCell`. The **local name** is the part after the last `#` or `/` (`UnitCell`).

### File formats

| Format | Extension | Notes |
|---|---|---|
| OWL/XML (RDF/XML) | .owl | Standard XML form; most common; the only one the original tools parsed |
| Turtle | .ttl | Compact, human-readable |
| JSON-LD | .jsonld | JSON-based linked data |
| N-Triples | .nt | One statement per line |

### Reading an ontology

Start with: (1) root classes; (2) the class hierarchy; (3) object properties (how classes relate); (4) data properties (what values each class carries).

### Namespaces

| Prefix | URI | Used for |
|---|---|---|
| owl | http://www.w3.org/2002/07/owl# | OWL constructs |
| rdfs | http://www.w3.org/2000/01/rdf-schema# | labels, comments, subClassOf |
| rdf | http://www.w3.org/1999/02/22-rdf-syntax-ns# | type, about, resource |
| xsd | http://www.w3.org/2001/XMLSchema# | data types |
| skos | http://www.w3.org/2004/02/skos/core# | preferred labels, definitions |
| dc | http://purl.org/dc/elements/1.1/ | Dublin Core metadata |

Standards the ontologies rely on: W3C OWL 2 and RDF Schema with XSD datatypes; SKOS; QUDT for physical units (`has unit`); International Tables for Crystallography for space group numbers 1–230 (Hermann–Mauguin symbols) and the 14 Bravais lattices.

## Part 2: CMSO (Computational Material Sample Ontology)

Describes computational material samples at the atomic scale: crystal structures, chemical composition, simulation cells and crystallographic defects. IRI `http://purls.helmholtz-metadaten.de/cmso/`, version 0.0.1, documentation ocdo.github.io/cmso. The ontology itself is licensed CC-BY-4.0.

### Core chain of relationships (per the declared domains and ranges)

```
Computational Sample
  |-- has material --> Material
  |                     '-- has structure --> Structure
  |                                            '-- (subclass) Crystal Structure
  |                                                  |-- has unit cell --> Unit Cell
  |                                                  |     |-- has basis --> Basis
  |                                                  |     |-- has lattice parameter --> Lattice Parameter
  |                                                  |     '-- has Bravais lattice (string)
  |                                                  |-- has space group --> Space Group
  |                                                  '-- has space group number (integer), has space group symbol (string)
  '-- has species --> Chemical Species
                        '-- has element --> Chemical Element
Atomic Scale Sample (subclass of Computational Sample)
  |-- has simulation cell --> Simulation Cell
  |     |-- has simulation cell length --> Simulation Cell Length
  |     |-- has simulation cell volume --> Simulation Cell Volume
  |     '-- has volume (float), has repetition x/y/z (integer)
  |-- has attribute --> Atom Attribute (Atomic Position, Atomic Velocity, ...)
  '-- has number of atoms (integer)
```

`has vector` and `has angle` have a range (Vector, Angle) but no declared domain; the guide describes them as used for unit cells and simulation cells.

### Usage patterns

- **FCC copper**: Material → Crystalline Material; Crystal Structure with space group number 225 and symbol "Fm-3m"; Unit Cell with Bravais lattice "cF" (face-centred cubic), lattice a = b = c = 3.615 Å, α = β = γ = 90°; Chemical Species → Chemical Element with symbol "Cu". (The numbers are crystallography facts, not part of the ontology.)
- **Polycrystalline steel**: Material → Polycrystal (subclass of Crystalline Material); Simulation Cell with has number of grains and has grain size; several Chemical Elements (Fe, C, ...).
- **Amorphous structure**: Material → Amorphous Material; no Crystal Structure (no unit cell, space group or Bravais lattice); the Simulation Cell still has vectors, angles and volume.

Atomic Position: Cartesian coordinates are preferred over fractional ones.

### Related ontologies (same OCDO family, not bundled)

| Ontology | Acronym | Focus |
|---|---|---|
| Atomistic Simulation Methods Ontology | ASMO | Simulation methods (DFT, MD, MC) |
| Crystallographic Defect Core Ontology | CDCO | Core defect vocabulary |
| Point Defect Ontology | PODO | Vacancies, interstitials |
| Plane Defect Ontology | PLDO | Grain boundaries, stacking faults |
| Line Defect Ontology | LDO | Dislocations |

CMSO's `Material` is equivalent to CDCO's `Material`, which lets defect descriptions attach to sample descriptions (`has crystallographic defect`, domain Crystalline Material).

## Part 3: ASMO (Atomistic Simulation Methods Ontology)

Describes **how** atomistic simulations are done: methods, algorithms, potentials, input parameters and calculated properties. CMSO describes **what** is simulated. IRI `http://purls.helmholtz-metadaten.de/asmo/`, version 1.0.0, 105 classes, 25 object properties, 16 data properties; licensed CC BY 4.0. It imports `Computational Sample`, `Simulation Cell`, `Plane` and `Vector` from CMSO, and provenance terms (Activity, Entity, Agent, used, wasGeneratedBy ...) from the W3C PROV vocabulary.

### Domain model (per the declared domains and ranges)

```
Activity (Simulation is a subclass)
  |-- has computational method --> Computational Method (DFT, MD, MC, Molecular Statics, AIMD)
  |-- has interatomic potential --> Interatomic Potential (LJ, EAM, MEAM, ML, Force Field, SW)
  '-- has statistical ensemble --> Statistical Ensemble
Simulation
  |-- uses simulation algorithm --> Simulation Algorithm (Thermostat, Barostat, EOS fit, ...)
  |-- has input parameter --> Input Parameter (Energy Cutoff, KPoint Mesh, Time Step, ...)
  '-- has output parameter --> Output Parameter
Density Functional Theory --has XC functional--> Exchange Correlation Energy Functional
Energy Calculation --has relaxation DOF--> Relaxation Degrees of Freedom
Computational Sample (from CMSO) --has calculated property--> Calculated Property
Calculated Property --was calculated by--> Activity
```

Note: the calculated property attaches to the **sample**, and `was calculated by` points back to the simulation. A simulation does not "have" a calculated property directly.

### Named implementations that are not OWL classes

The ASMO documentation describes specific implementations, but the OWL file does not declare them as classes or named individuals. Use the parent class in data and mention the specific name as a value or note:

- Thermostats: Andersen, Berendsen, Nose-Hoover, Langevin (parent: Thermostat).
- Barostats: Andersen, Berendsen, Parrinello-Rahman (parent: Barostat).
- Equation-of-state models: Birch-Murnaghan, Murnaghan, Vinet, Rose (parent: Equation of State Fit).
- Ensembles: microcanonical (NVE), canonical (NVT), isothermal-isobaric (NPT), grand canonical (parent: Statistical Ensemble, which has no subclasses).

### Usage patterns

**DFT energy calculation**
```
Energy Calculation (a Simulation)
  has computational method -> Density Functional Theory
  Density Functional Theory has XC functional -> Generalized Gradient Approximation (e.g. PBE)
  has input parameter -> Energy Cutoff (e.g. 500 eV); KPoint Mesh
Computational Sample has calculated property -> Total Energy, Formation Energy
  each was calculated by -> the Energy Calculation
```

**Molecular dynamics run**
```
Simulation
  has computational method -> Molecular Dynamics
  has interatomic potential -> Embedded Atom Model
  uses simulation algorithm -> Thermostat (e.g. Nose-Hoover), Barostat (e.g. Parrinello-Rahman)
  has statistical ensemble -> Statistical Ensemble (e.g. NPT)
  has input parameter -> Time Step
Computational Sample has calculated property -> Kinetic Energy, Potential Energy
```

**Elastic constants**
```
Energy Calculation
  has computational method -> Density Functional Theory
Computational Sample has calculated property -> Elastic Tensor, Bulk Modulus, Shear Modulus, Young's Modulus, Poisson's Ratio
```
