# CMSO term tables

Generated from the upstream pre-processed summary of `https://raw.githubusercontent.com/OCDO/cmso/main/cmso.owl` (generated 2026-02-25): 44 classes, 20 object properties, 33 data properties. Base IRI: `http://purls.helmholtz-metadaten.de/cmso/`. Only simple subclass links and declared domains/ranges are included; no reasoning was applied. A blank cell means the OWL file did not declare it, not that no relationship exists.

## Class hierarchy

Root classes have no parent. Indentation shows subclasses.

```
Angle
  - Lattice Angle
  - Simulation Cell Angle
Atom Attribute
  - Atomic Force
  - Atomic Position
  - Atomic Velocity
  - Coordination Number
  - Occupancy
Basis
Chemical Composition
Chemical Element
Chemical Species
  - Atom
  - Molecule
Computational Sample
  - Atomic Scale Sample
  - Macroscale Sample
  - Mesoscale Sample
  - Microscale Sample
  - Nanoscale Sample
Crystal Defect
Crystallographic Defect
Lattice Parameter
Material
  - Amorphous Material
  - Crystalline Material
    - Bicrystal
    - Polycrystal
Plane
  - Lattice Plane
Simulation Cell
Simulation Cell Length
Simulation Cell Volume
Space Group
Structure
  - Crystal Structure
  - Microstructure
Unit
Unit Cell
Vector
  - Lattice Vector
  - Normal Vector
  - Simulation Cell Vector
```

## Classes

| Label | Parent | IRI local name | Description |
|---|---|---|---|
| Amorphous Material | Material | AmorphousMaterial |  |
| Angle |  | Angle |  |
| Atom | Chemical Species | Atom |  |
| Atom Attribute |  | AtomAttribute |  |
| Atomic Force | Atom Attribute | AtomicForce |  |
| Atomic Position | Atom Attribute | AtomicPosition | Cartesian coordinates are preferred over direct (or fractional) coordinates. |
| Atomic Scale Sample | Computational Sample | AtomicScaleSample |  |
| Atomic Velocity | Atom Attribute | AtomicVelocity |  |
| Basis |  | Basis |  |
| Bicrystal | Crystalline Material | Bicrystal |  |
| Chemical Composition |  | ChemicalComposition |  |
| Chemical Element |  | ChemicalElement |  |
| Chemical Species |  | ChemicalSpecies | In this context, it refers to either an atom, ion or molecule. |
| Computational Sample |  | ComputationalSample |  |
| Coordination Number | Atom Attribute | CoordinationNumber | In the case of molecules, it refers to the number of atoms, molecules or ions bonded to a central atom of the molecule. Also known as lig... |
| Crystal Defect |  | CrystalDefect |  |
| Crystal Structure | Structure | CrystalStructure | In this context, the crystal structure refers to the idealized state, while the defect information is represented elsewhere (see Crystal ... |
| Crystalline Material | Material | cdos/cdco/CrystallineMaterial |  |
| Crystallographic Defect |  | cdos/cdco/CrystallographicDefect |  |
| Lattice Angle | Angle | LatticeAngle |  |
| Lattice Parameter |  | LatticeParameter | The lattice angles can also be considered lattice parameters (see Lattice Angle) |
| Lattice Plane | Plane | LatticePlane |  |
| Lattice Vector | Vector | LatticeVector | Note that it differs from the simulation cell vector. |
| Macroscale Sample | Computational Sample | MacroscaleSample |  |
| Material |  | Material | In the CMSO context, 'Material' refers to a theoretical entity and not necessarily a tangible object. |
| Mesoscale Sample | Computational Sample | MesoscaleSample |  |
| Microscale Sample | Computational Sample | MicroscaleSample |  |
| Microstructure | Structure | Microstructure |  |
| Molecule | Chemical Species | Molecule |  |
| Nanoscale Sample | Computational Sample | NanoscaleSample |  |
| Normal Vector | Vector | NormalVector |  |
| Occupancy | Atom Attribute | Occupancy | Note the difference from a total ratio or percentage of the occupancy of a site in the crystal structure (as defined in CIF) |
| Plane |  | Plane | The equation of a plane is 𝑎 𝑥 + 𝑏 𝑦 + 𝑐 𝑧 + 𝑑 = 0 , where 𝑎 , 𝑏 , and 𝑐 are the components of the normal vector ⃑ 𝑛 = ( 𝑎 , 𝑏 , 𝑐 ) , wh... |
| Polycrystal | Crystalline Material | Polycrystal |  |
| Simulation Cell |  | SimulationCell |  |
| Simulation Cell Angle | Angle | SimulationCellAngle |  |
| Simulation Cell Length |  | SimulationCellLength |  |
| Simulation Cell Vector | Vector | SimulationCellVector | Note that it differs from the lattice vector. |
| Simulation Cell Volume |  | SimulationCellVolume |  |
| Space Group |  | SpaceGroup |  |
| Structure |  | Structure |  |
| Unit |  | http://qudt.org/schema/qudt/Unit |  |
| Unit Cell |  | UnitCell |  |
| Vector |  | Vector |  |

## Object properties (link one class to another)

| Property | Domain (subject) | Range (object) |
|---|---|---|
| has angle |  | Angle |
| has attribute | Atomic Scale Sample | Atom Attribute |
| has basis | Unit Cell | Basis |
| has crystallographic defect | Crystalline Material | Crystallographic Defect |
| has element | Chemical Species | Chemical Element |
| has lattice parameter | Unit Cell | Lattice Parameter |
| has material | Computational Sample | Material |
| has normal vector | Plane | Normal Vector |
| has simulation cell | Atomic Scale Sample | Simulation Cell |
| has simulation cell length | Simulation Cell | Simulation Cell Length |
| has simulation cell volume | Simulation Cell | Simulation Cell Volume |
| has space group | Crystal Structure | Space Group |
| has species | Computational Sample | Chemical Species |
| has structure | Material | Structure |
| has unit | Thing | Unit |
| has unit cell | Crystal Structure | Unit Cell |
| has vector |  | Vector |
| is calculated property of |  |  |
| is defect of |  |  |
| is material of |  |  |

## Data properties (link a class to a value)

| Property | Domain (subject) | Value type |
|---|---|---|
| has alternative name | Thing | string |
| has angle alpha | Angle | float |
| has angle beta | Angle | float |
| has angle gamma | Angle | float |
| has atomic percent | Chemical Element | float |
| has Bravais lattice | Unit Cell | string |
| has chemical symbol | Chemical Element | string |
| has component x | Vector | float |
| has component y | Vector | float |
| has component z | Vector | float |
| has distance from origin | Plane | float |
| has element ratio | Chemical Element | float |
| has grain size | Simulation Cell | float |
| has identifier | Thing | string |
| has length x | Simulation Cell Length | float |
| has length y | Simulation Cell Length | float |
| has length z | Simulation Cell Length | float |
| has name | Thing | string |
| has number of atoms | Atomic Scale Sample | integer |
| has number of grains | Simulation Cell | float |
| has path | Atom Attribute | string |
| has reference | Thing | anyURI |
| has repetition x | Simulation Cell | integer |
| has repetition y | Simulation Cell | integer |
| has repetition z | Simulation Cell | integer |
| has space group number | Crystal Structure | integer |
| has space group symbol | Crystal Structure | string |
| has symbol | Thing | string |
| has vacuum direction | Simulation Cell | string |
| has vacuum length | Simulation Cell | float |
| has value | Thing | float |
| has volume | Simulation Cell | float |
| has weight percent | Chemical Element | float |
