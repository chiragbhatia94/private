# LLD

LLD Fundamentals:

- Delivery Framework
    - Requirement - 5 mins
    - Entities & Relationships - 3 mins
    - Class Design - 10-15 mins
    - Code - 10 mins
    - Extensibility - 5 mins
- Design Principles
    - General Purpose
        - KISS - Keep it simple stupid: dont add unnecessary complexity if not needed, make code extendable but not complex
        - DRY - Do not repeat yourself: keep logical things as functions that can be called from multiple places
        - YAGNI - You arent gonna need it: dont overcomplicate things and make sure to not add unnecessary features that will not be used
        - Separation of Concerns: Single class should address one concern
        - Law of Demeter: One class should only be interacting with its sibling, not going into the chain of their children.
    - SOLID Principles
        - SRP - Single Responsibility Principle: One class should have 1 responsibility
        - OCP - Open Close Principle: We should be open to new features but close for modification of existing for adding a new feature
        - LSP - Liskov Substitution Principle: Child should not contradict the behaviour of parent
        - ISP - Interface Segregation Principle: Interface not be that large that when implemented, some methods do not make sense for the child to be implemented
        - DIP - Dependency Inversion Principle: high-level and low-level modules should both depend on abstractions. A service should depend on a PaymentMethod interface, not directly on StripePayment.
- OOP Concepts
    - Abstraction: business logic is abstracted in detailed functions that can be called , telling what it does by hiding how it does
    - Encapsulation: encapsulate variables and functions in one & dont expose variables to be accessible from outside directly
    - Inheritance: one class inheriting the feature from another
    - Polymorphism: overrides and ability to change the behaviour of inherited functions in case of need & overloading. It means different objects can respond to the same method call in their own way through a shared interface.
- Design Patterns
    - Construction Patterns
        - Factory: To generate instances of a sibling of classes with a single factory method
        - Singleton: for a class that should have only one instance, like DB instance
        - Builder: when attributes are large in number, and constructor is becoming complex
    - Structural
        - Decorator: adds optional features to a class, this new decorator class in inheriting the base and is like a drop in replacement or just it adds features
        - Adaptor: to adapt an diff class to work like an existing class in order to get uniformity
        - Facade: Orchestrator that doesnt worry about internal deep logic and has calls abstracted functions / classes to perform a task
    - Behavioural
        - Strategy: Ability to provide diff behaviours at runtime to a class by passing a Strategy class object as reference
        - Observer: when one change has to be propagated to multiple places
        - State Machine: When we have a state machine driven flow and the flow needs to go from one state to another and action and behaviours have guardrails

Concurrency

- Correctness
    - Common issues like check-and-update & read-modify-write
    - Solutions
        - Coarse grained locking: synchronize in java to provide mutual exclusion
        - Fine grained locking: controlled granular locks on resource to avoid starvation
        - Read write lock: for heavily skewed read workloads
        - Atomic Variables: for single variable locks that keep some count etc
        - Thread confinement: partition data to avoid contention
        - Conditional Locking
- Coordination
    - Common issues like process requests asynchronously & handling bursty traffic
    - Solutions
        - Shared state coordination using blocking queue
        - Message passing coordination using actors that have their own queues
- Scarcity
    - Common issues
        - Limit concurrent operations
        - Limit aggregated consumption
        - Reuse expensive objects
        - Maximize resource utilization
    - Solutions
        - Semaphores
        - Resource pooling using Blocking Queue
        - Maximization using Work Stealing, Batching, Adaptive Sizing