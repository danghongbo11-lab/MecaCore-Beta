[中文说明](README.zh-CN.md)

# MecaCore Beta

MecaCore is a Windows desktop finite element analysis tool that puts AI prediction, an AI assistant, and smart sizing optimization in front of the solver chain — with the real solve always as the reference.

### AI features

- **AI prediction**: a PI-DeepONet surrogate predicts displacement and stress fields. Every AI-predicted result carries a grade — Usable (≤5%), Screening only (5–10%), or Display only (>10%) — and is explicitly marked Unrated when there is no data. No invented confidence. FEM results are the reference and stay ungraded.
- **AI assistant**: drive parameter optimization, bracket assessment, and other tools in natural language, with each step visible as it runs. Bring your own LLM API key; it is stored in Windows Credential Manager and is not bundled with the software. If your stated objective differs from what a tool actually optimizes, the assistant confirms with you before running.
- **Smart sizing**: constrained Bayesian optimization where every iteration runs a real CalculiX solve with a reaction-force balance audit. Example: the built-in L-bracket, 12 iterations, mass 1.0609 → 0.9303 kg (−12.30%), peak von Mises stress 148.28 MPa against a 150 MPa cap, 12/12 audits passed.
- AI-suggested parameters and predictions must be reviewed by a qualified engineer. They do not replace solver verification or code-required sign-off.

### Solver chain

Import a STEP model → generate a C3D10 second-order tetrahedral mesh → solve with the official, unmodified CalculiX 2.23 → strength checks → bilingual (Chinese/English) Word calculation report. UI and reports support Chinese and English (follows system language, switchable in settings). Internal units are mm-N-MPa-t, with switchable US customary units (in / lbf / ksi) at input, display and report edges; the English UI defaults to US customary on first launch, the Chinese UI to metric. Material costs take an independent currency selection (CNY / USD / EUR): enter prices at your local market rates — the software performs no FX conversion, and saved prices always keep the currency they were entered in.

Release benchmark: 37/37 passing.

> **Important**: Beta results must be reviewed by a qualified engineer and do not replace statutory sign-off or code-required checks. The software is provided free for testing "as is", with no warranty of fitness for any particular engineering purpose.

### Download

Download the default installer from this repository's Releases and verify the published SHA-256 checksum. This Beta provides the default build only; no offline build is offered.

The official CalculiX 2.23 solver is bundled — install and solve, nothing else to download or configure.

The installer is not code-signed yet, so Windows may show an "unknown publisher" prompt. Download only from this repository's Releases, verify the checksum first, then install. Installation is interactive; no silent install is offered.

### Verified scope

See the RELEASE_SCOPE document bundled with the installer. Physics, element types, and load cases not listed there are unverified/unsupported — do not base engineering decisions on them.

Explicitly unsupported (selection): creep, damage and fracture prediction, kinematic/combined hardening, Riks and snap-back, hexahedral meshing.

### Known limitations

- Fallback meshing (fTetWild) uses straight mid-edge nodes; curved surfaces are approximated. If a specified curved face cannot be reliably recovered, the software stops with an explicit error instead of silently misplacing loads.
- Geometry repair is off by default and must be enabled manually; repairs remain bound by shape-preservation limits and are rejected when they exceed them.
- Multi-root assembly STEP files: only the first root is analyzed; additional roots are called out in the UI/log.
- Without usable OpenGL (e.g. a VM without GPU drivers), report contour plots fall back to CPU software rendering, noted in the log; interactive 3D in such environments is not covered. A machine with proper GPU drivers is recommended.
- The AI assistant requires your own LLM API key, stored in Windows Credential Manager; no key is bundled.

### Feedback

Please use Issues and include: version, Windows version, GPU and driver, reproduction steps, and relevant logs. **Do not upload confidential or third-party-restricted CAD files**; a sanitized minimal model is best.

### Third-party components

Third-party notices and an SBOM are bundled. CalculiX runs as a separate process; how its corresponding source is provided is stated in the bundled notices.
