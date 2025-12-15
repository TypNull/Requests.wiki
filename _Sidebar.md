<details>
 <summary>[[Home]]</summary>

  - [What is Shard.Requests?](Home#what-is-requests)
  - [Core Concepts](Home#core-concepts)
  - [Installation](Home#installation)
  - [Quick Start Guide](Home#quick-start-guide)
  - [Key Features](Home#key-features)
  - [Architecture Overview](Home#architecture-overview)
  - [Use Cases](Home#use-cases)
</details>

<details>
 <summary>[[Base Classes]]</summary>

 - Base classes
   - [IRequest](Base-Classes#textcolororangeicolornonerequest-interface)
   - [Request<>](Base-Classes#textrequestcolorlightbluetoptionscolornonecolorlightgreentcompletedcolornonecolormaroontfailedcolornone-abstract-class)
   - [RequestReturn](Base-Classes#textrequestreturn-class)
   - [RequestHandler](Base-Classes#textrequesthandler-class)
 - Container
   - [RequestContainer](Base-Classes#textrequestcontainercolororangetoptionscolornone-class)
   - [ProgressableContainer](Base-Classes#textprogressablecontainercolororangetoptionscolornone)
   - [IProgressableRequest](Base-Classes#textcolororangeicolornoneprogressablerequest-interface)
 - Implementation
   - [OwnRequest](Base-Classes#textcolorgreenowncolornonerequest-class)
</details>

<details>
 <summary>[[Options]]</summary>

- [IRequestOptions](Options#textcolororangeicolornonerequestoptionscolorlightgreentcompletedcolornonecolormaroontfailedcolornone)
- [RequestOptions](Options#textrequestoptionscolorlightgreentcompletedcolornonecolormaroontfailedcolornone-record)
- [RequestState](Options#textrequeststate-enum)
- [RequestPriority](Options#textrequestpriority-enum)
</details>

<details>
 <summary>[[Examples]]</summary>

 - [Basic Examples](Examples#basic-examples)
 - [File Operations](Examples#file-operations)
 - [HTTP Requests](Examples#http-requests)
 - [Database Operations](Examples#database-operations)
 - [Game Development](Examples#game-development)
 - [Progress Tracking](Examples#progress-tracking)
 - [Advanced Patterns](Examples#advanced-patterns)
</details>

<details>
 <summary>[[Advanced Features]]</summary>

 - [Cooperative Yielding](Advanced-Features#cooperative-yielding)
 - [Subsequent Request Chaining](Advanced-Features#subsequent-request-chaining)
 - [Custom Request Handlers](Advanced-Features#custom-request-handlers)
 - [Dynamic Parallelism Control](Advanced-Features#dynamic-parallelism-control)
 - [SynchronizationContext Marshaling](Advanced-Features#synchronizationcontext-marshaling)
 - [IValueTaskSource Integration](Advanced-Features#ivaluetasksource-integration)
 - [Custom State Machines](Advanced-Features#custom-state-machines)
 - [Priority Channel Internals](Advanced-Features#priority-channel-internals)
 - [Advanced Container Patterns](Advanced-Features#advanced-container-patterns)
</details>

<details>
 <summary>[[Architecture]]</summary>

 - [Type Hierarchy](Architecture#type-hierarchy)
 - [State Machine Design](Architecture#state-machine-design)
 - [Priority Queue Implementation](Architecture#priority-queue-implementation)
 - [Channel Architecture](Architecture#channel-architecture)
 - [Request Lifecycle](Architecture#request-lifecycle)
 - [Container Architecture](Architecture#container-architecture)
 - [Thread Safety Mechanisms](Architecture#thread-safety-mechanisms)
 - [Performance Optimizations](Architecture#performance-optimizations)
</details>