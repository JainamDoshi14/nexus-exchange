# NEXUS — Exchange and Market Simulation Engine

NEXUS is a Java-based financial exchange simulation platform designed
to explore order matching algorithms, market microstructure, concurrent
systems, and high-performance software engineering.

## Project Status

Currently in development — Discovery and Requirements Engineering.

## Objectives

- Build a deterministic price-time priority matching engine from scratch.
- Implement efficient order book data structures.
- Support order placement, cancellation, and partial execution.
- Develop a modular and maintainable software architecture.
- Ensure correctness through automated testing.
- Evaluate latency, throughput, and memory consumption.
- Explore agent-based market simulations.

## Planned Features

- Limit and market orders
- Price-time priority matching
- Real-time order book
- Partial order execution
- Order cancellation
- Virtual trading accounts
- Risk management
- REST APIs and WebSockets
- Performance benchmarking
- Autonomous market simulation agents

## Planned Technology Stack

| Component | Technology |
|---|---|
| Core Engine | Java 21 |
| Build System | Maven |
| Testing | JUnit |
| Backend | Spring Boot |
| Database | PostgreSQL |
| Frontend | React and TypeScript |
| Benchmarking | JMH |
| Research and Analytics | Python |
| Deployment | Docker |
| CI/CD | GitHub Actions |

## Development Roadmap

- [x] Project selection
- [x] Project charter
- [x] Repository initialization
- [ ] Requirements engineering
- [ ] System architecture and design
- [ ] Core matching engine
- [ ] Risk and account management
- [ ] Backend and database integration
- [ ] Real-time market data
- [ ] Frontend dashboard
- [ ] Testing and benchmarking
- [ ] Market simulation
- [ ] Deployment

## Documentation

- [Project Charter](docs/project-charter.md)

## Development Methodology

The project follows an Agile incremental development approach,
emphasizing correctness, automated testing, iterative development,
performance evaluation, and continuous documentation.

## Disclaimer

NEXUS is an educational and research-oriented simulation platform.
It does not facilitate real-money trading or execute orders on live
financial exchanges.
