This page is the reference for how Java code in Uyuni is structured. It formalizes the accepted best-practice RFCs and the conventions agreed on top of them.

- **Reasoning, alternatives and worked examples:** the RFC linked in each section.
- **Review:** [`java/CODING_STANDARDS.md`](https://github.com/uyuni-project/uyuni/blob/master/java/CODING_STANDARDS.md) condenses these rules for reviewers and for Copilot code review. It must not contradict this page.

## Scope

- The rules apply to **new code and code that is changed anyway**. Existing code that breaks them does not have to be rewritten; moving it to the right component when touching it is encouraged but not required.
- They apply regardless of the package a class is in (`com.redhat.rhn`, `com.suse.*`, ...).
- They are conventions, not laws. Exceptions are fine when there is a good reason, explained in the PR.

## Components and boundaries

### The components

| Component | One-line responsibility |
|-----------|-------------------------|
| **Controller / Handler** (entry point) | Receives an external request, calls a Manager, translates the result back |
| **Manager** | Implements business rules, validation and orchestration |
| **Factory** | Reads and writes persistent data |
| **Entity** | Maps one database row; holds persistent state and relationships |
| **DTO** | Carries data across a boundary; holds no behavior |
| **Mapper** | Converts data from one representation to another |

A class is classified by its **role**, not by its name.

### Controller / Handler (entry point)

Anything that receives input from outside the business logic and dispatches work:

| Kind | Recognised by |
|------|---------------|
| Struts Actions (legacy Web UI) | `extends RhnAction`, `RhnSetAction`, `RhnListAction`, `DispatchAction`, ... |
| Spark controllers (Web UI) | `com.suse.manager.webui.controllers` |
| XMLRPC handlers | `extends BaseHandler`, `*Handler` |
| Taskomatic jobs | `extends RhnJavaJob`, `implements RhnJob` |
| Message / event actions | `implements MessageAction`, `*EventMessageAction` |

**Responsibilities**
- extract and parse input (request parameters, XMLRPC arguments, job parameters, event payload)
- check input *shape*: required parameters present, correct types, parseable formats
- resolve the caller (logged-in user, org) and pass it to the Manager
- delegate the work to one or more Managers
- translate the result into the protocol's format (JSON, XMLRPC struct, job result)
- translate Manager exceptions into protocol errors (HTTP status, XMLRPC fault)

**Must not**
- contain business logic (e.g. checking whether a channel has child channels before deleting it)
- access the database: no Factory calls, Hibernate sessions or queries
- modify Entities
- call another entry point, of the same or a different protocol. Shared logic goes in a Manager; shared presentation helpers (parameter parsing, rendering) go in a helper class. Inheriting from a common base class is fine.

### Manager

Managers are where business logic lives. Each one groups the operations of one functional area. This is the Service Layer role (Fowler, PoEAA).

**Responsibilities**
- expose complete business operations. If a caller would need the result of one Manager call to make the next, or would have to make calls in a specific order, that sequence belongs inside one Manager method.
- enforce business rules and business validation (permissions, state, invariants)
- orchestrate Factories, other Managers and external systems (Salt, Cobbler, ...)
- throw exceptions that describe what went wrong (e.g. `ChannelHasChildrenException`); each entry point decides how to report them

**Must not**
- know which protocol called it: no Spark `Request`/`Response`, XMLRPC types, HTTP status codes or JSON
- build queries or use Hibernate sessions directly; that goes through a Factory
- throw or return errors specific to one entry point, i.e. types that exist for one entry point or carry a protocol detail (fault codes, HTTP statuses, UI messages). This holds even when the Manager is only called by one entry point today. Use standard or domain exceptions that describe what went wrong; when several errors must be reported together (e.g. validating many fields), the Uyuni error reporting structure (`UyuniErrorReport`) can be used. Each entry point translates them into its own format.

**Naming:** business-logic classes are named `*Manager`. New classes named `*Service` are not created for this role.

### Factory

The persistence component: the Repository role (Fowler, PoEAA). Uyuni kept the name "Factory" because the existing Factories already played this role.

**Naming caveat:** "Factory" here is **not** the GoF Factory pattern. A persistence Factory is recognised by `extends HibernateFactory` or direct use of the Hibernate session or mode queries. Classes such as `SerializerFactory` or `HandlerFactory` only build objects; they are not Factories in the sense of this page and these rules do not apply to them.
**Responsibilities**
- CRUD and queries for one Entity or a closely related group of Entities
- hide the persistence technology (HQL, named queries, native SQL, `datasource` mode queries)

**Must not**
- contain business rules, e.g. Java logic deciding which data the caller gets or when an operation happens; that goes in the Manager
- call Managers
- call other Factories; a Manager orchestrates several Factories
- return DTOs tied exclusively to one kind of caller (a Web UI screen, the XMLRPC API). DTOs any caller can use are fine.

### Entity

A Jakarta Persistence entity (not the DDD Entity, which also carries domain behavior).

**Responsibilities**
- map a database row: fields, relationships, Hibernate annotations
- keep its own state consistent: simple invariants on its own fields (e.g. `setName` rejects null when the column is `NOT NULL`)

**Must not**
- call Managers, Factories or any static lookup
- open sessions, run queries, or trigger side effects (Salt calls, events, emails)
- know about other users of the data (UI, API)

### DTO

A data carrier across any boundary (Manager ↔ entry point, Factory projection, external API payload).

**Must not**
- contain behavior beyond trivial accessors, `equals`/`hashCode`/`toString`, or derived read-only values computed from its own fields
- call any other component, or any static method that does I/O or lookups
- be a Hibernate-managed Entity

### Mapper

Converts one representation into another as a pure function: Entity to DTO, DTO to JSON or XMLRPC struct, Salt or external API payload to DTO. Not Fowler's Data Mapper (object ↔ database), which is Hibernate's job.

**Must not**
- query, persist, or call Managers
- make business decisions. If the conversion depends on a rule, the Manager decides and passes the result in.

### Dependency rules

Only the calls drawn below are allowed. A call that is not in the diagram is not expected to exist.

```mermaid
graph LR
    subgraph EP["Entry points"]
        C["Controller (Struts / Spark)"]
        H["Handler (XMLRPC)"]
        J["Job / MessageAction"]
    end
    C --> M[Manager]
    H --> M
    J --> M
    M --> F[Factory]
    M --> X["other Manager / external system (Salt, ...)"]
    F --> DB[(Database)]
```

## Changing these rules

1. Agree the change: maybe a new RFC, or a team discussion for a clarification.
2. Update this page.
3. Open a PR updating `java/CODING_STANDARDS.md` so that review (human and Copilot) follows the new rule.
