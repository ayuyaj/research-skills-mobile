# ASMO term tables

Generated from the upstream pre-processed summary of `https://raw.githubusercontent.com/OCDO/asmo/main/asmo.owl` (generated 2026-02-25): 105 classes, 25 object properties, 16 data properties. Base IRI: `http://purls.helmholtz-metadaten.de/asmo/`. Only simple subclass links and declared domains/ranges are included; no reasoning was applied. A blank cell means the OWL file did not declare it, not that no relationship exists.

## Class hierarchy

Root classes have no parent. Indentation shows subclasses.

```
Activity
  - Mathematical Operation
    - Addition
    - Division
    - Exponentiation
    - Multiplication
    - Subtraction
  - Simulation
    - Energy Calculation
    - Free Energy Calculation
  - Structure Manipulation
    - Point Defect Creation
    - Spatial Transformation
      - Rotation
      - Shear
      - Translation
Agent
  - Organization
  - Person
  - SoftwareAgent
Calculated Property
  - Bulk Modulus
  - Elastic Constant
  - Elastic Tensor
  - Flow Stress
  - Formation Energy
  - Kinetic Energy
  - Poisson's Ratio
  - Potential Energy
  - Shear Modulus
  - Simulation Cell Length
  - Simulation Cell Volume
  - Specific Heat Capacity
  - Strain
  - Thermal Expansion Coefficient
  - Thermodynamic Free Energy
    - Gibbs Free Energy
    - Helmholtz Free Energy
  - Total Energy
  - Total Magnetic Moment
  - Virial Pressure
  - Yield Stress
  - Young’s Modulus
Computational Method
  - Ab Initio Molecular Dynamics
  - Density Functional Theory
  - Molecular Dynamics
  - Molecular Statics
  - Monte Carlo Method
    - Kinetic Monte Carlo Method
Computational Sample
Entity
Exchange Correlation Energy Functional
  - Generalized Gradient Approximation
  - Hybrid Functional
    - Hybrid Generalized Gradient Approximation
    - Hybrid Meta Generalized Gradient Approximation
  - Local Density Approximation
  - Meta Generalized Gradient Approximation
Interatomic Potential
  - Embedded Atom Model
  - Force Field
  - Lennard-Jones Potential
  - Machine Learning Potential
  - Modified Embedded Atom Model
  - Stillinger-Weber Potential
Physical Quantity
  - Energy
    - Free Energy
  - Force
  - Length
  - Mass
  - Pressure
  - Stress
  - Temperature
  - Time
    - Simulation Run Time
    - Simulation Time
  - Volume
Plane
Relaxation Degrees of Freedom
Simulation Algorithm
  - ANNNI Model
  - Barostat
  - Compression Test
  - Equation of State Fit
  - Nanoindentation
  - Quasi-Harmonic Approximation
  - Tensile Test
  - Thermodynamic Integration
  - Thermostat
Simulation Cell
Simulation Parameter
  - Input Parameter
    - Energy Cutoff
    - KPoint Mesh
    - Number Of Ionic Steps
    - Periodic Boundary Condition
    - Strain Rate
    - Time Step
    - Volume Range
  - Output Parameter
Statistical Ensemble
Unit
Vector
```

## Classes

| Label | Parent | IRI local name | Description |
|---|---|---|---|
| ANNNI Model | Simulation Algorithm | ANNNImodel | In the simplest case of the comparison in stability of fcc versus hcp lattices, fcc corresponds to the ‘ferromagnetic’ arrangement of spi... |
| Ab Initio Molecular Dynamics | Computational Method | AbInitioMolecularDynamics |  |
| Activity |  | http://www.w3.org/ns/Activity |  |
| Addition | Mathematical Operation | Addition |  |
| Agent |  | http://www.w3.org/ns/Agent |  |
| Barostat | Simulation Algorithm | Barostat |  |
| Bulk Modulus | Calculated Property | BulkModulus |  |
| Calculated Property |  | CalculatedProperty | A calculated property is a property of a material resulting from a calculation or simulation. |
| Compression Test | Simulation Algorithm | CompressionTest |  |
| Computational Method |  | ComputationalMethod |  |
| Computational Sample |  | cmso/ComputationalSample |  |
| Density Functional Theory | Computational Method | DensityFunctionalTheory |  |
| Division | Mathematical Operation | Division |  |
| Elastic Constant | Calculated Property | ElasticConstant |  |
| Elastic Tensor | Calculated Property | ElasticTensor |  |
| Embedded Atom Model | Interatomic Potential | EmbeddedAtomModel |  |
| Energy | Physical Quantity | Energy |  |
| Energy Calculation | Simulation | EnergyCalculation | This activity does not specify the way the energy is calculated, it can be used to refer to a rigid calculation or also to energy minimiz... |
| Energy Cutoff | Input Parameter | EnergyCutoff |  |
| Entity |  | http://www.w3.org/ns/Entity |  |
| Equation of State Fit | Simulation Algorithm | EquationOfStateFit |  |
| Exchange Correlation Energy Functional |  | https://w3id.org/mdo/calculation/ExchangeCorrelationEnergyFunctional | An ExchangeCorrelationEnergyFunctional is a functional to compute the exchange correlation energy. |
| Exponentiation | Mathematical Operation | Exponentiation |  |
| Flow Stress | Calculated Property | FlowStress |  |
| Force | Physical Quantity | Force | According to Newton's second law of motion, force is the product of mass and acceleration (F = ma). |
| Force Field | Interatomic Potential | MolecularForceField |  |
| Formation Energy | Calculated Property | FormationEnergy | It is typically calculated as the difference between the total energy of the system containing the defect or structure and the total ener... |
| Free Energy | Energy | FreeEnergy |  |
| Free Energy Calculation | Simulation | FreeEnergyCalculation |  |
| Generalized Gradient Approximation | Exchange Correlation Energy Functional | https://w3id.org/mdo/calculation/GeneralizedGradientApproximation | A GeneralizedGradientApproximation is a classification of exchange correlation energy functionals that only use the local value of the el... |
| Gibbs Free Energy | Thermodynamic Free Energy | GibbsFreeEnergy |  |
| Helmholtz Free Energy | Thermodynamic Free Energy | HelmholtzFreeEnergy |  |
| Hybrid Functional | Exchange Correlation Energy Functional | https://w3id.org/mdo/calculation/HybridFunctional | A hybrid functional is a classification of exchange correlation energy functionals that combine exact exchange from HartreeFock theory wi... |
| Hybrid Generalized Gradient Approximation | Hybrid Functional | https://w3id.org/mdo/calculation/HybridGeneralizedGradientApproximation | A hybrid generalized gradient approximation is a classification of exchange correlation energy functionals that combine exact exchange fr... |
| Hybrid Meta Generalized Gradient Approximation | Hybrid Functional | https://w3id.org/mdo/calculation/HybridMetaGeneralizedGradientApproximation | A hybrid meta generalized gradient approximation is a classification of exchange correlation energy functionals that combine exact exchan... |
| Input Parameter | Simulation Parameter | InputParameter |  |
| Interatomic Potential |  | InteratomicPotential |  |
| KPoint Mesh | Input Parameter | KPointMesh |  |
| Kinetic Energy | Calculated Property | KineticEnergy |  |
| Kinetic Monte Carlo Method | Monte Carlo Method | KineticMonteCarloMethod |  |
| Length | Physical Quantity | Length | Length is can also be understood to mean the longest dimension of an object. |
| Lennard-Jones Potential | Interatomic Potential | Lennard-JonesPotential |  |
| Local Density Approximation | Exchange Correlation Energy Functional | https://w3id.org/mdo/calculation/LocalDensityApproximation | A LDA is a classification of exchange correlation energy functionals that only use the local value of the electronic density. |
| Machine Learning Potential | Interatomic Potential | MachineLearningPotential | Some of the most commonly used MLIP are: Atomic Cluster Expansion (ACE), Moment Tensor Potential (MTP) and Neural Network Potential (NNP) |
| Mass | Physical Quantity | Mass |  |
| Mathematical Operation | Activity | MathematicalOperation |  |
| Meta Generalized Gradient Approximation | Exchange Correlation Energy Functional | https://w3id.org/mdo/calculation/MetaGeneralizedGradientApproximation | A MetaGeneralizedGradientApproximation is a classification of exchange correlation energy functionals that only use the local value of th... |
| Modified Embedded Atom Model | Interatomic Potential | ModifiedEmbeddedAtomModel |  |
| Molecular Dynamics | Computational Method | MolecularDynamics |  |
| Molecular Statics | Computational Method | MolecularStatics |  |
| Monte Carlo Method | Computational Method | MonteCarloMethod |  |
| Multiplication | Mathematical Operation | Multiplication |  |
| Nanoindentation | Simulation Algorithm | Nanoindentation |  |
| Number Of Ionic Steps | Input Parameter | NumberOfIonicSteps |  |
| Organization | Agent | http://www.w3.org/ns/Organization |  |
| Output Parameter | Simulation Parameter | OutputParameter |  |
| Periodic Boundary Condition | Input Parameter | PeriodicBoundaryCondition |  |
| Person | Agent | http://www.w3.org/ns/Person |  |
| Physical Quantity |  | PhysicalQuantity |  |
| Plane |  | cmso/Plane | The equation of a plane is 𝑎 𝑥 + 𝑏 𝑦 + 𝑐 𝑧 + 𝑑 = 0 , where 𝑎 , 𝑏 , and 𝑐 are the components of the normal vector ⃑ 𝑛 = ( 𝑎 , 𝑏 , 𝑐 ) , wh... |
| Point Defect Creation | Structure Manipulation | PointDefectCreation |  |
| Poisson's Ratio | Calculated Property | PoissonsRatio |  |
| Potential Energy | Calculated Property | PotentialEnergy |  |
| Pressure | Physical Quantity | Pressure |  |
| Quasi-Harmonic Approximation | Simulation Algorithm | QuasiHarmonicApproximation |  |
| Relaxation Degrees of Freedom |  | RelaxationDOF | The instances of this class indicate the type of relaxation allowed, i.e. relaxation of the atomic positions, cell volume and cell shape. |
| Rotation | Spatial Transformation | Rotation |  |
| Shear | Spatial Transformation | Shear |  |
| Shear Modulus | Calculated Property | ShearModulus |  |
| Simulation | Activity | Simulation |  |
| Simulation Algorithm |  | SimulationAlgorithm |  |
| Simulation Cell |  | cmso/SimulationCell |  |
| Simulation Cell Length | Calculated Property | SimulationCellLength |  |
| Simulation Cell Volume | Calculated Property | SimulationCellVolume |  |
| Simulation Parameter |  | SimulationParameter |  |
| Simulation Run Time | Time | SimulationRunTime |  |
| Simulation Time | Time | SimulationTime |  |
| SoftwareAgent | Agent | http://www.w3.org/ns/SoftwareAgent |  |
| Spatial Transformation | Structure Manipulation | SpatialTransformation | The spatial transformations that involve translation or rotation are generally considered rigid body or Euclidean transformations, since ... |
| Specific Heat Capacity | Calculated Property | SpecificHeatCapacity |  |
| Statistical Ensemble |  | StatisticalEnsemble |  |
| Stillinger-Weber Potential | Interatomic Potential | StillingerWeberPotential |  |
| Strain | Calculated Property | Strain |  |
| Strain Rate | Input Parameter | StrainRate |  |
| Stress | Physical Quantity | Stress |  |
| Structure Manipulation | Activity | StructureManipulation |  |
| Subtraction | Mathematical Operation | Subtraction |  |
| Temperature | Physical Quantity | Temperature |  |
| Tensile Test | Simulation Algorithm | Tensile_Test |  |
| Thermal Expansion Coefficient | Calculated Property | ThermalExpansionCoefficient |  |
| Thermodynamic Free Energy | Calculated Property | ThermodynamicFreeEnergy |  |
| Thermodynamic Integration | Simulation Algorithm | ThermodynamicIntegration | It is commonly used in molecular simulations to calculate free energies of solvation, binding, or phase transitions. |
| Thermostat | Simulation Algorithm | Thermostat |  |
| Time | Physical Quantity | Time |  |
| Time Step | Input Parameter | TimeStep |  |
| Total Energy | Calculated Property | TotalEnergy |  |
| Total Magnetic Moment | Calculated Property | TotalMagneticMoment |  |
| Translation | Spatial Transformation | Translation |  |
| Unit |  | http://qudt.org/schema/qudt/Unit |  |
| Vector |  | cmso/Vector |  |
| Virial Pressure | Calculated Property | VirialPressure |  |
| Volume | Physical Quantity | Volume |  |
| Volume Range | Input Parameter | VolumeRange |  |
| Yield Stress | Calculated Property | YieldStress |  |
| Young’s Modulus | Calculated Property | YoungsModulus |  |

## Object properties (link one class to another)

| Property | Domain (subject) | Range (object) |
|---|---|---|
| actedOnBehalfOf | Agent | Agent |
| generated | Activity | Entity |
| has calculated property | Computational Sample | Calculated Property |
| has computational method | Activity | Computational Method |
| has input parameter | Simulation | Input Parameter |
| has interatomic potential | Activity | Interatomic Potential |
| has output parameter | Simulation | Output Parameter |
| has plane | Shear | Plane |
| has relaxation DOF | Energy Calculation | Relaxation Degrees of Freedom |
| has shear plane | Shear | Plane |
| has simulation parameter | Simulation |  |
| has statistical ensemble | Activity | Statistical Ensemble |
| has unit |  | Unit |
| has vector |  | Vector |
| has XC functional | Density Functional Theory | Exchange Correlation Energy Functional |
| influenced |  |  |
| used | Activity | Entity |
| uses simulation algorithm | Simulation | Simulation Algorithm |
| was calculated by | Calculated Property | Activity |
| wasAssociatedWith | Activity | Agent |
| wasAttributedTo | Entity | Agent |
| wasDerivedFrom | Entity | Entity |
| wasGeneratedBy | Entity | Activity |
| wasInfluencedBy |  |  |
| wasInformedBy | Activity | Activity |

## Data properties (link a class to a value)

| Property | Domain (subject) | Value type |
|---|---|---|
| endedAtTime | Activity | dateTime |
| has addend | Addition | float |
| has base | Exponentiation | float |
| has difference | Subtraction | float |
| has dividend | Division | float |
| has divisor | Division | float |
| has exponent | Exponentiation | float |
| has factor | Multiplication | float |
| has minuend | Subtraction | float |
| has product | Multiplication | float |
| has quotient | Division | float |
| has reference | Thing | anyURI |
| has subtrahend | Subtraction | float |
| has sum | Addition | float |
| has value | Thing | float |
| startedAtTime | Activity | dateTime |
