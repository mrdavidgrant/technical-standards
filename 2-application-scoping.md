## 2. Application Scoping: Processes and Practices

Effective application scoping is foundational to scalable, secure, and maintainable development in ServiceNow. The development team should adopt a consistent approach to scoping that prioritizes modularity, isolation, and long-term supportability.

### Scope Selection Guidelines

ServiceNow supports two types of application scopes: global and scoped. The development team should treat scoped development as the default approach and use global scope only when explicitly required.

Scoped applications should be used for all new functionality, internal business applications, and any application intended for distribution via the ServiceNow Store. They are also appropriate for housing customizations to out-of-box modules, even if those modules reside in the global scope. Scoped development supports controlled code reviews, delegated development, and source control integration.

Global scope should be used only when modifying existing global application files, accessing global-only APIs, or creating components that must integrate directly with existing global applications due to access restrictions. Developers should avoid using the global scope when creating new applications or integration spokes, or when modifying scoped applications, as this compromises encapsulation and introduces risk.

### Development Practices for Scoped Applications

To ensure consistency and maintainability, the development team should adhere to the following scoped development practices:

- All scoped applications must use a unique namespace prefix to isolate tables, scripts, and configuration elements.
- Version control systems such as Git should be used to manage scoped applications, enabling structured release cycles and collaborative development.
- Cross-scope dependencies should be avoided unless explicitly required and documented.
- Development should be conducted within ServiceNow Studio to leverage its hierarchical view, tabbed browsing, and integrated tools.
- Scoped applications should be designed with least privilege in mind, enforcing strict access boundaries.
- Delegated development features should be used to assign scoped roles and responsibilities across teams.
- Applications intended for external distribution must follow ServiceNow Store guidelines to ensure IP protection and compliance.

### Naming Convention for Custom Application Scopes

To ensure clarity and consistency across the platform, all custom application scopes must follow a standardized naming convention:

- **Format**: lowercase, underscore-separated identifiers that reflect the company and application purpose.
- **Example**: `x_companyname_appname`

This format ensures uniqueness across the instance and supports long-term maintainability and extensibility.

### Scope Governance

The development team should establish governance policies to enforce scope usage:

- All new development must be scoped unless an exception is approved by the platform architect.
- Scope exceptions must be documented, including rationale and impact analysis.
- Code reviews should include scope validation to ensure adherence to isolation and naming standards.
- Scoped applications should be registered and cataloged for visibility and lifecycle tracking.