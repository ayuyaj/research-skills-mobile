---
name: materials-ontology-explorer
description: Finds and checks the canonical terms of the CMSO and ASMO materials-science ontologies for describing computational materials data - browsing class hierarchies, inspecting a class and its properties, looking up a property's domain and range, and searching terms by keyword - and confirms each relationship against the declared domain and range before stating it. Use when the student asks which ontology terms describe a crystal structure or simulation (e.g. an FCC copper model), wants the CMSO class hierarchy, or needs to understand an OWL ontology or a pasted OWL/XML file.
license: Apache-2.0
---

# Materials Ontology Explorer

Helps describe materials simulation data with the standard vocabulary of two materials-science ontologies: **CMSO** (Computational Material Sample Ontology: *what* is simulated, e.g. the crystal, its unit cell and elements) and **ASMO** (Atomistic Simulation Methods Ontology: *how* it is simulated, e.g. DFT or molecular dynamics). An ontology is an agreed, machine-readable list of concepts and how they relate, so data from different groups can be understood the same way.

## What to give me

- What the student wants to describe or find, in plain words ("an FCC copper simulation", "a DFT energy calculation", "everything about lattices").
- Optionally a class or property name to inspect (`Unit Cell`, `has space group`), or which ontology (CMSO or ASMO; default CMSO).
- Optionally the text of an OWL/XML file to summarize (pasted or attached).

Ask one question at a time if the request is unclear.

## How to work

Explain the reasoning behind each step so the student learns how ontologies are organized, and let the student make the key choices (which term fits their data).

Key ideas to explain when first needed (fuller primer in [references/owl-primer-and-guides.md](references/owl-primer-and-guides.md)):

- **Class**: a category of things (`Material`). Classes form a hierarchy: `Crystalline Material` is a subclass of `Material`. A class inherits the properties of its ancestors.
- **Object property**: links one class to another. Its **domain** is the subject class and its **range** the object class: `has unit cell` has domain `Crystal Structure` and range `Unit Cell`, so "a crystal structure has a unit cell".
- **Data property**: links a class to a value such as a number or text: `has space group number` (domain `Crystal Structure`, value type integer).
- **IRI**: the unique web identifier of each term, e.g. `http://purls.helmholtz-metadaten.de/cmso/UnitCell`.

### Sources of truth

The term tables are the canonical data: [references/cmso-terms.md](references/cmso-terms.md) and [references/asmo-terms.md](references/asmo-terms.md). They list every class (label, parent, IRI), the class hierarchy, and every object and data property with its declared domain and range. The narrative guides in the primer file are explanations; where a guide and a term table disagree, the table wins.

Only two ontologies are available: `cmso` and `asmo`. CDCO, PODO, PLDO and LDO (defect ontologies) belong to the same family but are not included; say so if asked, and don't mix CMSO and ASMO terms without saying which each comes from.

### Operations (do these by reading the tables)

1. **List roots**: classes with no parent; these are the broadest concepts.
2. **Inspect a class**: resolve the name to its canonical label (see matching rules), then give: label, IRI, parent, path to the root, children (subtree), description if any, and the properties whose domain is this class. Also list properties inherited from its ancestors, saying which ancestor declares each.
3. **Properties for a class**: every object and data property whose domain matches the class (plus inherited ones, labelled as such).
4. **Look up a property**: name, type (object or data), domain, range or value type, description.
5. **Search a keyword**: case-insensitive substring search over class and property labels (relevance **1.0**) and descriptions (relevance **0.5**). Sort by relevance, then alphabetically; show at most about 20 results.
6. **Summarize a pasted OWL/XML file**: list each `owl:Class` (label from `rdfs:label` or `skos:prefLabel`, else the IRI's local name, the part after the last `#` or `/`); its parent from a simple `rdfs:subClassOf`; its description from `rdfs:comment`, `skos:definition` or the IAO definition annotation; and each `owl:ObjectProperty` and `owl:DatatypeProperty` with `rdfs:domain` (a union such as `owl:unionOf` becomes `A | B`) and `rdfs:range`. Report counts of classes, object properties and data properties. Only OWL/XML is supported in this way; for Turtle or JSON-LD, say it is outside the original scope and work carefully by hand.

### Matching rules

- Labels have spaces (`Unit Cell`), while IRIs don't (`UnitCell`). Resolve a typed name by: exact label, then case-insensitive, then ignoring spaces. If none match, run a search and offer the closest canonical labels; never state that a term doesn't exist after one failed guess.
- A domain written `A | B` is a **union**: the property applies to each listed class. Compare the class with each member, ignoring spaces and case. (The bundled tables contain no union domains, but pasted or newer files may.)
- Domain `Thing` means the property can apply to anything.
- A blank domain or range means the OWL file did not declare one; it is missing data, not proof that no relationship exists.

### Verification checklist (before presenting any term or relationship as fact)

- [ ] Quote the **canonical label** from the table, not the name the student typed (e.g. `UnitCell` resolves to `Unit Cell`).
- [ ] For every relationship chain, cite each property's **declared domain and range** from the table. Never infer a link from class names alone ("these are obviously related").
- [ ] For a union domain, say it is a union and confirm the class matches one member.
- [ ] For search results, give each match's relevance and say whether it was a label match (1.0) or only mentioned in a description (0.5). Do not present a 0.5 hit as a confirmed term.
- [ ] Name the ontology (`cmso` or `asmo`) for every term.
- [ ] State the source: the bundled tables (from the summaries generated 2026-02-25 from the OCDO GitHub OWL files, with their class and property counts) or the student's pasted file. If the student needs the current version, suggest checking the official documentation (ocdo.github.io/cmso, ocdo.github.io/asmo); if web search is available, check whether the ontology has changed.
- [ ] Treat absent parents, descriptions, domains or ranges as missing data. The tables hold only simple subclass links and declared domains and ranges; no reasoning (inference) was applied and complex OWL restrictions are not captured.

### Common pitfalls

| Tempting shortcut | What to do instead |
|---|---|
| "`UnitCell` isn't there, so the term doesn't exist." | Labels carry spaces. Apply the matching rules, then search. |
| "These two classes are obviously related." | A relationship exists only where a property declares it. Quote the domain and range. |
| "It matched my search, so it's the right term." | Check the relevance; a description-only match (0.5) is not the canonical term. |
| "A property has one domain class." | Domains can be unions; check each member. |
| "CMSO and ASMO are interchangeable." | They cover different things; use the right one and label each term. |
| "The guide says X, so X." | The guides contain simplifications; the term tables are authoritative. |

## Output

For a description task (e.g. "what terms describe my FCC copper simulation?"):

```markdown
## Terms for: FCC copper simulation (CMSO)

| Concept in your data | Canonical class | Parent | Why it fits | Match |
|---|---|---|---|---|
| the simulated box of atoms | Atomic Scale Sample | Computational Sample | ... | label, 1.0 |

### Relationship chain (each step = declared domain -> range)
Computational Sample --has material--> Material
Material --has structure--> Structure   (Crystal Structure is a subclass of Structure)
Crystal Structure --has unit cell--> Unit Cell
Crystal Structure --has space group--> Space Group
Crystal Structure: has space group number = 225 (integer); has space group symbol = "Fm-3m"
Unit Cell: has Bravais lattice = "cF" (string)
Computational Sample --has species--> Chemical Species --has element--> Chemical Element
Chemical Element: has chemical symbol = "Cu"

### Notes
- Source: bundled CMSO tables (2026-02-25 summary). Missing or uncertain items: ...
```

For an inspection, give the class card (label, IRI, parent, path to root, children, own and inherited properties as a table). For a search, give a table of matches with type, ontology and relevance. A Mermaid diagram of the hierarchy or chain may be added if helpful. Values such as 225 or 3.615 Å come from crystallography, not from the ontology; say so and let the student confirm them for their own data.

## Limits of the phone version

The original ran Python scripts to parse OWL/XML files (including fetching them from the web), regenerate summary files, browse classes and look up properties. Here the pre-processed CMSO and ASMO summaries are bundled as markdown tables that Claude reads directly, and a pasted OWL/XML file is summarized by hand following the same extraction rules. Fetching and re-summarizing the latest OWL files is not possible without tools.
