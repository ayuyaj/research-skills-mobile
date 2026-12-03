# Code Release Preparation

Prepare a research code repository for public release. The student shares the repository (a GitHub link, a pasted file tree and key files, or uploaded files); Claude audits it and drafts the changes. The student applies them.

## Step 1: Repository assessment

Before any changes, audit the current state:

1. **Sensitive content scan**
   - API keys, tokens, passwords (look for strings like `api_key`, `token`, `secret`, `password`, long random-looking strings).
   - Hard-coded paths specific to the researcher's computer.
   - Internal URLs or private infrastructure.
   - Personal information in comments or data.
   If the student can run commands, suggest a quick search such as `grep -rniE "api_key|token|secret|password" .` and ask them to paste the results.

2. **Dependency audit**
   - List all dependencies with pinned versions.
   - Identify proprietary or restricted-license dependencies.
   - Flag abandoned or unmaintained dependencies.
   - Confirm every dependency installs from the standard package indexes.

3. **Code organisation**
   - Dead code, debugging leftovers, scratch files.
   - Duplicated code that should be one function.
   - Overly complex code that can be simplified.

## Step 2: Repository structure

A publishable research repository should have:

```
project/
  README.md            # installation, usage, citation
  LICENSE              # an explicit license
  requirements.txt     # or pyproject.toml with pinned versions
  setup.py / setup.cfg # package installation (if packaged)
  src/                 # source code
  scripts/             # training, evaluation, inference scripts
  configs/             # configuration files
  data/                # sample data or download instructions
  checkpoints/         # download instructions (not the weights)
  results/             # key result files referenced in the paper
```

## Step 3: Reproducibility checklist

For each experiment in the paper:

- [ ] A config file exists and matches the paper's hyperparameters.
- [ ] Random seeds are set and documented.
- [ ] The training command is documented end to end.
- [ ] The evaluation command produces the reported numbers (see check 6, Evaluation integrity, in [SKILL.md](../SKILL.md)).
- [ ] Data preprocessing is scripted, not manual.
- [ ] Hardware needs are documented (GPU type, memory, time).
- [ ] Dependencies are version-pinned.

## Step 4: README structure

A research README must include:

1. Title and one-line description.
2. Paper link (arXiv, venue page).
3. A visual (architecture diagram, key result figure or demo).
4. Installation (step by step, tested on a clean environment).
5. Quick start (inference on one example, in fewer than 5 commands).
6. Training (full reproduction commands).
7. Evaluation (reproduces the paper's numbers).
8. Model zoo / checkpoints (download links with expected metrics).
9. Citation (BibTeX block).
10. License.

Draft the README from the student's real details; leave clearly marked placeholders for anything not provided (links, metrics). Never invent download links or numbers.

## Step 5: Code cleanup

Minimal, targeted cleanup:
1. **Remove** debugging prints, commented-out code, scratch experiments.
2. **Replace** hard-coded paths with configurable ones (command-line arguments or environment variables).
3. **Add** docstrings to public functions (not internal helpers).
4. **Document** the main entry points clearly.
5. **Do not** refactor working code for style. It adds risk for no benefit.

## Step 6: License choice

Help the student choose:

| License | Allows commercial use | Requires attribution | Copyleft |
|---|---|---|---|
| MIT | Yes | Yes | No |
| Apache 2.0 | Yes | Yes | No (includes a patent grant) |
| GPL 3.0 | Yes | Yes | Yes (derivative works must use GPL too) |
| CC BY 4.0 | Yes | Yes | No (for non-code) |
| CC BY-NC 4.0 | No | Yes | No (for non-code) |

Default recommendation: MIT for code, CC BY 4.0 for datasets and models. Check that the chosen license is compatible with the licenses of included code, data and pretrained weights; if a school or supervisor has a policy, it comes first.

## Step 7: Pre-release testing

Before publishing (the student runs these, for example in Colab):
1. Clone into a fresh folder.
2. Follow the README installation steps exactly.
3. Run the quick-start commands.
4. Rerun check 6 (Evaluation integrity) from [SKILL.md](../SKILL.md) on the fresh clone.
5. Check that no sensitive information is in the Git history (removing a file now does not remove it from old commits).
6. Compare every number in the README and model cards with the paper's tables.

## Output

1. **Audit report**: sensitive content found, dependency issues, dead code.
2. **Action list**: specific files to change, remove or add.
3. **README draft**: following the structure above.
4. **Reproducibility checklist**: status per experiment.
