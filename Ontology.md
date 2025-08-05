# Ontology

This page provides definitions for key terms, roles, and concepts used throughout the Web4Articles project. Each important noun or concept is defined to ensure shared understanding and traceability.

## Definitions

### SCRUM
A lightweight agile framework for managing and completing complex projects. SCRUM emphasizes iterative progress, collaboration, and adaptability.

### Ontology
Ontology is a branch of philosophy that studies the nature of being, existence, and the categories of being and their relationships. In information science and knowledge management, an ontology is a structured framework for organizing information, defining the types, properties, and interrelationships of entities in a particular domain.

### PMO (Project Management Office)
A group or department within an organization that defines and maintains project management standards and processes.

### ScrumMaster
A SCRUM role responsible for facilitating the SCRUM process, removing impediments, and ensuring the team follows agile practices.

### Sprint
A fixed-length iteration (usually 1-4 weeks) in SCRUM during which a set of work is completed and made ready for review.

### Task
A unit of work to be completed within a sprint. Tasks are tracked and documented for transparency and accountability.

### Submodule
A separate git repository included within the main repository, allowing modular development and version control.

### Wiki
A collaborative documentation space, here implemented as a folder in the repository, containing project knowledge, definitions, and guides.

---

Add new terms as they are introduced in the project. Each definition should be clear, concise, and agreed upon by the team.

### Logger
An environment-aware logging utility used throughout the project. The Logger supports log levels (debug, info, warn, error) and is designed to be non-intrusive in production, only emitting output when explicitly enabled. See `Logger.ts` for implementation and usage.

### CMMI (Capability Maturity Model Integration)
A process and behavioral model for process improvement and organizational maturity. See [CMMI.md](./CMMI.md) for the five levels and detailed definitions.

### DRY Principle (Don't Repeat Yourself)
A software engineering principle that states every piece of knowledge must have a single, unambiguous, authoritative representation within a system. In this project, DRY applies to code, documentation, and process.

### Verification Principle
After any automated or scripted action, always verify the intended effect (e.g., file creation, output, or state change) and document any discrepancies for process improvement. This supports traceability and CMMI Level 4 maturity.
