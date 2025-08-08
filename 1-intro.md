# Introduction

This document defines the technical standards and best practices for ServiceNow development. Its purpose is to ensure consistency, maintainability, and quality across all implementations, regardless of client environment or project scope. By adhering to these standards, development teams can deliver scalable, performant, and upgrade-safe solutions that align with ServiceNow’s platform capabilities and design philosophy.

This document is intended for ServiceNow developers, implementers, and architects. It assumes familiarity with core ServiceNow concepts and development tools. Acronyms and principles are defined where appropriate to ensure clarity and shared understanding.

This document is versioned and maintained by the ServiceNow development leadership team or designated project leads. Updates should be made periodically to reflect platform changes, evolving best practices, and feedback from implementation teams.

# Guiding Principles of ServiceNow Development

## User Experience First

All development decisions should prioritize the end-user experience. Solutions must be intuitive, responsive, and aligned with the workflows and expectations of the users they serve. This includes minimizing unnecessary clicks, optimizing form layouts, and ensuring accessibility across devices and roles.

## Out-of-Box First, then Configure, Integrate, then Customize

ServiceNow provides extensive out-of-box (OOB) functionality. Developers must first seek to leverage OOB features before considering configuration, integration, or customization. The recommended order of implementation is:

1. **Out-of-Box** – Use native platform features and modules.  
2. **Configure** – Adjust settings and behavior without altering core code.  
3. **Integrate** – Connect with external systems using supported methods.  
4. **Customize** – Only when necessary, extend or modify platform behavior with custom code.

Customization of OOB functionality must be explicitly documented and communicated to the client. The business must provide written justification for the change, including its necessity and expected impact. All customizations must be reviewed and approved by both Project and Platform technical leadership before implementation.

This approach ensures maximum compatibility with platform upgrades, reduces technical debt, and maintains transparency with stakeholders.

## Simplicity (KISS and DRY Principles)

Development should follow the “Keep It Simple, Stupid” (KISS) and “Don’t Repeat Yourself” (DRY) principles. Solutions must be as simple as possible while avoiding unnecessary duplication. Code and configuration should be modular, reusable, and abstracted where appropriate to reduce redundancy and improve maintainability.

While simplicity discourages over-engineering, thoughtful abstraction is preferred over repeated logic or duplicated components. Reuse of scripts, UI policies, and configuration patterns promotes consistency and reduces the risk of errors. The goal is to strike a balance between clarity and efficiency, ensuring that solutions are both easy to understand and scalable.

## Maintainability, Performance, Upgradability, Security (MPUS)

All development must be evaluated against the MPUS criteria:

- **Maintainability** – Code should be readable, well-documented, and modular.  
- **Performance** – Solutions must be optimized for speed and resource efficiency.  
- **Upgradability** – Avoid practices that block or complicate platform upgrades.  
- **Security** – Follow secure coding practices and respect access controls.

These principles ensure long-term sustainability and operational integrity of the platform.

---