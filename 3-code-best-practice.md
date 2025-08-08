## 3. Code Quality & Scripting Best Practices

Establishing and enforcing scripting standards is essential for building maintainable, performant, and secure applications in ServiceNow. The development team should follow consistent principles across all server-side and client-side scripts, with centralized management of constants and configuration references.

### 3.1 General Scripting Principles

All scripts should be written with clarity, simplicity, and reusability in mind. The development team must prioritize the DRY (Don't Repeat Yourself) principle to reduce redundancy, improve maintainability, and ensure consistent behavior across the platform.

- **Don't Repeat Yourself (DRY):** Avoid duplicating logic across scripts. Shared functions and utilities must be centralized in Script Includes or reusable modules.
- **Keep It Simple, Stupid (KISS):** Code should be clean, concise, and easy to understand. Avoid unnecessary complexity and over-engineering.
- **Modular Code:** Break logic into discrete, reusable components. Encapsulate related functionality in Script Includes to promote reuse and simplify testing.
- **Descriptive Naming:** Use meaningful variable and function names that clearly convey purpose. Avoid ambiguous abbreviations and single-letter identifiers.
- **Avoid Hardcoding:** Do not hardcode values such as sys_ids, configuration flags, or URLs. Use system properties or centralized constants to allow dynamic control and reduce risk during upgrades.
- **Enclose Code in Functions:** Encapsulate logic within functions to prevent variable scope issues, reduce side effects, and improve readability.
- **Variable Verification:** Always verify the value of variables before use. Null or undefined values can lead to unpredictable results, runtime warnings, or script failures.

### 3.2 Server-Side Scripting

Server-side scripts include Business Rules, Script Includes, and Scheduled Jobs. These scripts must be optimized for performance and reliability.

**Performance Optimization:**

- Minimize database operations by applying filters, limits, and aggregation.
- Use `setLimit()` when querying large tables to restrict the number of returned records.
- Prefer `GlideAggregate` over `getRowCount()` for efficient row counting.
- Avoid unnecessary dot-walking; use `getValue()` or `addQuery()` with `addEncodedQuery()` to reduce extra queries.
- Use asynchronous processing (`Async Business Rules`, `executeAsync()`) for long-running tasks to avoid locking resources.
- Centralize integration calls in Script Includes to reduce redundancy and improve maintainability.
- Avoid `gs.sleep()` in production code; it freezes threads and causes performance bottlenecks.
- Do not use `eval()` or `Function(string)` due to security risks and incompatibility with Content Security Policy (CSP) environments.

**Business Rules Specifics:**

- Understand execution types: Before, After, Async, and Display.
- Always define conditions to ensure execution only when necessary.
- Prevent recursion by avoiding `current.update()` within Business Rule scripts.
- Prefer Script Includes over global Business Rules for reusable logic, as they load only when called.

### 3.3 Client-Side Scripting

Client-side scripts include Client Scripts and UI Policies. These scripts should enhance user experience without compromising performance.

- Use UI Policies for simple field manipulations (read-only, mandatory, hidden) instead of Client Scripts.
- Use Client Scripts for input validation and dynamic behavior.
- Include `isLoading` and `newValue` checks in `onChange` scripts to prevent unnecessary execution.
- Minimize server lookups. Use `g_scratchpad` for form-load data and asynchronous `GlideAjax` for dynamic requests. Avoid `GlideRecord` and `g_form.getReference()` callbacks on the client side.
- Avoid direct DOM manipulation; use the GlideForm API (`g_form`) for UI changes.
- Do not use global Client Scripts, as they load on every page and can cause browser delays.

### 3.4 Managing Constants & System Properties

Centralized management of configuration references is essential for maintainability, consistency, and control across scoped applications. The development team must define all reusable configuration keys—especially system property names—in a dedicated Script Include. These constants should reference the names of system properties, not their values, and be accessed at runtime using `gs.getProperty()`.

**Constants:**

Each scoped application must include a Script Include named using the format: `scope_name.Constants`

This Script Include should be:

- Non-instantiable (`Client Callable = false`)
- Structured to define static constants directly on the class

**Naming Convention:**

- Constants should be written in all uppercase with underscores.
- Each constant should represent the name of a system property or other reusable key.

**Example Script Include: my_scope.Constants**

``` javascript
var Constants = Class.create();

// System property name constants
Constants.MAX_RETRIES_PROPERTY  = 'my_scope.max_retries';
Constants.API_BASE_URL_PROPERTY = 'my_scope.api.base_url';
Constants.ENABLE_SYNC_PROPERTY  = 'my_scope.integration.enable_sync';
```

**Usage in Scripts:**

``` javascript
var maxRetries = gs.getProperty(my_scope.Constants.MAX_RETRIES_PROPERTY);
```

This structure ensures that all property references are centralized, traceable, and consistent across the application.

**System Properties:**

System properties should be used to externalize values that may vary by environment or require runtime control. They are ideal for managing integration settings, feature toggles, and configurable limits.

- Access system properties using `gs.getProperty()` with the constant reference.
- Convert returned values to the appropriate data type for logic and comparisons.
- Property keys should follow a consistent naming convention aligned with the application scope.

By referencing system property names through a centralized constants Script Include, the development team enforces scoped boundaries, simplifies configuration management, and improves code readability and maintainability.
