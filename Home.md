Welcome to the `sabi` (Go) wiki!

## Documentation

### 📄 [Realizing Capability Models for Data Access and Data Entities in Go](https://github.com/sttk/sabi/wiki/Realizing-Capability-Models-for-Data-Access-and-Data-Entities-in-Go)

An architectural proposal that leverages Go's structural typing and type embedding to apply "Capability" concepts to data access and entities, resolving traditional domain modeling challenges while improving affinity with AI-driven development.

**Key Topics Covered:**

* **Challenges in Traditional Design Patterns:** Addressing the trade-offs between safety and performance caused by bloated Repository patterns and "All-Powerful Domain Entities" in DDD/ORM environments.
* **sabi's Data Access Model:** Transforming business logic requirements into minimal interface-based "Capabilities" and utilizing Go’s type embedding for flexible functional composition.
* **Proposal for Capability Views in Entities:** A technique to maintain "All-Powerful Entities" as a single source of truth for schema changes while safely slicing them into granular "Data Views" tailored to specific use cases using Go’s structural typing.
* **Design Benefits for the AI Era:** Strict adherence to the Principle of Least Privilege (PoLP) and the Interface Segregation Principle (ISP) to restrict the context provided to LLMs, thereby improving code generation precision and preventing hallucinations.

[Read the wiki page →](https://github.com/sttk/sabi/wiki/Realizing-Capability-Models-for-Data-Access-and-Data-Entities-in-Go)
