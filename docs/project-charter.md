# NEXUS — Project Charter

**Version:** 0.1  
**Project start:** December 8, 2026  
**Target completion:** March 25, 2027  
**Status:** Discovery

## 1. Project Title

NEXUS — High-Performance Exchange and Market Simulation Engine

## 2. Problem Statement

Financial exchanges require reliable and efficient software systems to process orders, maintain market state and execute transactions according to clearly defined matching rules.

Understanding these systems requires knowledge of data structures, algorithms, concurrency, financial mathematics and software engineering.

This project aims to design and implement a simulated financial exchange that demonstrates these principles in a controlled and reproducible environment.

## 3. Project Objectives

- Develop a deterministic price-time priority order matching engine in Java.
- Investigate alternative data structures for efficient order book management.
- Implement order placement, execution, partial execution and cancellation.
- Design a modular software architecture with documented interfaces.
- Provide simulated accounts, portfolio management and market data.
- Verify system correctness through automated testing.
- Evaluate system performance using reproducible benchmarks.
- Explore agent-based market simulation as an advanced extension.

## 4. Project Scope

### In Scope

- Simulated financial assets and virtual accounts
- Limit and market orders
- Continuous order matching
- Order book management
- Transaction history
- Risk validation
- Backend APIs
- Real-time market data
- Software modelling and documentation
- Functional and non-functional testing
- Performance analysis

### Out of Scope

- Real-money trading
- Integration with live exchange order execution
- Regulatory certification
- Production-grade financial clearing and settlement
- High-availability infrastructure across multiple data centres

## 5. Development Methodology

The project will follow an Agile incremental development approach, with iterative delivery, automated testing, regular code reviews and continuous documentation.

## 6. Success Criteria

The project will be considered successful when it correctly processes supported orders according to the specified matching policy, maintains consistent order and account states, provides reproducible test results, and demonstrates a functional simulated exchange through a usable interface.

Performance results will be measured and documented rather than assumed.

## 7. Learning Objectives

- Java and object-oriented programming
- Data structures and algorithm design
- Software architecture
- Concurrent programming
- Backend development
- Database management
- Automated software testing
- Financial market microstructure
- Technical documentation and communication

## 8. Constraints

The project must be suitable for academic submission by March 25, 2027, and will be developed within available computational resources and study time.

Advanced features will be prioritized only after the core exchange functionality is stable.