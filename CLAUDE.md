# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Testing
```bash
# Run all tests
uv run pytest

# Run tests with coverage report
uv run pytest --cov=optionc --cov-report=html

# Run a specific test file
uv run pytest tests/test_option.py

# Run a specific test function
uv run pytest tests/test_option.py::test_option_creation
```

### Package Management
```bash
# Install dependencies including dev dependencies
uv sync --dev

# Add a new dependency
uv add package-name

# Add a development dependency
uv add --dev package-name
```

### Build and Distribution
```bash
# Build the package
uv build

# Install the package locally for development
uv pip install -e .
```

## Code Architecture

This is a functional programming library implementing Rust and Scala inspired funcitional primitives for Python. The core architecture follows these principles:

### Core Type System
- **Option[T]**: Abstract base class that serves as both a type annotation and factory constructor
- **Some[T]**: Concrete implementation for values that exist
- **Nil**: Singleton implementation for missing/null values (uses NilType internally)

### Key Design Patterns

**Factory Constructor Pattern**: `Option(value)` automatically creates `Some(value)` for non-None values or `Nil()` for None, mimicking Scala's Option companion object.

**Singleton Pattern**: Nil uses a singleton pattern to ensure only one empty instance exists across the application.

**Monadic Operations**: All transformations (map, flat_map, filter) follow monadic laws and return new Option instances rather than mutating existing ones.

### Module Structure
- `src/monadc/either/` - Either/Left/Right
- `src/monadc/option/` - Option/Some/Nil
- `src/monadc/result/` - Result/Ok/Err
- `src/monadc/try_/` - Try/Success/Failure


### Testing Strategy
Tests are organized by module with comprehensive coverage of:
- Type system correctness (Option factory behavior)
- Monadic law compliance
- Exception handling in both safe and unsafe variants
- Edge cases and error conditions
- Decorator functionality

## Important Implementation Details

When working with the codebase, be aware that:

1. **Circular Import Handling**: The modules use lazy imports within methods to avoid circular dependencies between Option, Some, and Nil.

2. **Type Safety**: The library uses generic types throughout. When adding new methods, maintain the TypeVar pattern with T and U for input/output types.

3. **Scala Compatibility**: The API closely mirrors Scala's Option type. When adding new functionality, prefer Scala-compatible method names and behaviors.

4. **Exception Handling Philosophy**: The library distinguishes between expected nulls (handled by Option) and unexpected errors (exceptions that should propagate), except in explicitly "safe" methods.
