# Microservices Architecture Governance Platform

A Python-based proof-of-concept demonstrating Solution Architect competencies for microservice platform design. Showcases Domain Driven Design, CQRS event segregation, API contract testing, architecture conformance scoring, and UML documentation generation.

## What It Demonstrates

- **DDD bounded context modelling** — service boundary validation, context map analysis, and anti-corruption layer checks
- **CQRS event segregation** — command/query separation enforcement with event sourcing patterns
- **API contract testing** — REST and WebSocket endpoint contract validation
- **Architecture conformance scoring** — rule-based conformance engine for microservice design standards
- **UML documentation generation** — automated sequence diagram and dependency graph output

## Stack

- Python 3.10+ (stdlib only for core logic)
- `pytest` for test coverage
- Targets .NET/AWS microservice architecture patterns

## Project Structure

```
src/
  architecture_engine/
    ddd_context_validator.py      # DDD bounded context boundary analysis
    cqrs_segregation_checker.py   # Command/query separation validator
    api_contract_tester.py        # REST/WebSocket contract tests
    conformance_scorer.py         # Architecture conformance scoring
    uml_generator.py              # Sequence diagram & dependency graph generator
tests/
  test_ddd_context_validator.py
  test_cqrs_segregation_checker.py
  test_api_contract_tester.py
  test_conformance_scorer.py
  test_uml_generator.py
requirements.txt
```

## Running Tests

```bash
pip install -r requirements.txt
pytest -v --tb=short
```

## Sample Output

```
=== ARCHITECTURE CONFORMANCE REPORT ===
Platform: Payments Microservices Platform
Services analysed: 8
DDD context violations: 0
CQRS segregation score: 100% (all read/write paths separated)
API contracts validated: 24/24
Architecture conformance score: 97/100 — PASS
UML artifacts generated: 8 sequence diagrams, 1 dependency graph
```
