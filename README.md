# monadc

Comprehensive functional programming monads for Python - Option, Either, Try, Result types with full MyPy support and dual Scala/Rust APIs.

## Installation

```bash
pip install monadc
```

## Quick Start

```python
from monadc import Option, Some, Nil, Result, Ok, Err, Either, Left, Right

# Option monad - safe null handling
user_email = Option("john@example.com")  # Some("john@example.com")
empty_value = Option(None)               # Nil()

# Safe transformations with dual API support
result = (user_email
          .map(str.upper)                # Scala-style
          .and_then(lambda s: Some(s.split('@')[1]))  # Rust-style  
          .filter(lambda s: 'EXAMPLE' in s))

print(result.unwrap_or("unknown"))      # "EXAMPLE.COM"

# Result monad - error handling
def divide(a: int, b: int) -> Result[float, str]:
    return Ok(a / b) if b != 0 else Err("Division by zero")

success = divide(10, 2).map(lambda x: x * 2)  # Ok(10.0)
failure = divide(10, 0).map(lambda x: x * 2)  # Err("Division by zero")

# Either monad - union types
user_data = Right("valid@email.com").map(str.upper)  # Right("VALID@EMAIL.COM")
error_case = Left("Invalid input")                   # Left("Invalid input")

# Pattern matching (Python 3.10+) - A major feature!
def handle_user_input(user_input: str) -> str:
    user_option = Option(user_input.strip() if user_input else None)
    
    match user_option:
        case Some(name) if len(name) > 0:
            return f"Hello, {name}!"
        case Some(""):
            return "Name cannot be empty"
        case Nil():
            return "Please provide a name"

print(handle_user_input("Alice"))  # Hello, Alice!
print(handle_user_input(""))       # Please provide a name

# Result pattern matching with exception handling
computation = Try(lambda: 100 / int(user_input or "0"))

match computation:
    case Success(result):
        print(f"Calculation result: {result}")
    case Failure(ZeroDivisionError()):
        print("Cannot divide by zero!")
    case Failure(ValueError()):
        print("Invalid number format")
```

## Core Monads

### Option Monad - Null Safety

```python
from monadc import Option, Some, Nil

# Factory constructor
Option("hello")     # Some("hello")
Option(42)          # Some(42)
Option(None)        # Nil()
Option([])          # Some([]) - empty collections are valid

# Direct construction
Some("direct")      # Some("direct")
Nil()              # Nil()
```

### Result Monad - Error Handling

```python
from monadc import Result, Ok, Err

# Successful results
success = Ok("data")
processed = success.map(str.upper)  # Ok("DATA")

# Error results
error = Err("failed")
no_change = error.map(str.upper)    # Err("failed")

# Chaining operations
result = (Ok(10)
          .map(lambda x: x * 2)
          .and_then(lambda x: Ok(x + 5))  # Ok(25)
          .unwrap_or(0))
```

### Either Monad - Union Types

```python
from monadc import Either, Left, Right

# Success case (Right-biased)
success = Right("valid data")
result = success.map(str.upper)     # Right("VALID DATA")

# Error case
error = Left("error message")
no_change = error.map(str.upper)    # Left("error message")
```

### Try Monad - Exception Handling

```python
from monadc import Try, Success, Failure

# Safe computation
safe_calc = Try(lambda: 10 / 2)     # Success(5.0)
unsafe_calc = Try(lambda: 10 / 0)   # Failure(ZeroDivisionError)

# Transform successes, preserve failures
result = safe_calc.map(lambda x: x * 2)  # Success(10.0)
```

## Dual API Support

The library provides both Scala-style and Rust-style APIs for maximum flexibility:

```python
from monadc import Option, Some, Ok, Err

# Scala-style API
value = Some(5)
result = (value
          .map(lambda x: x * 2)
          .filter(lambda x: x > 5)
          .flat_map(lambda x: Some(x + 1))
          .get_or_else(0))

# Rust-style API (same functionality)
value = Some(5)
result = (value
          .map(lambda x: x * 2)
          .filter(lambda x: x > 5)
          .and_then(lambda x: Some(x + 1))
          .unwrap_or(0))

# Mixed usage is fully supported
result = (Ok("hello")
          .map(str.upper)           # Common to both
          .and_then(lambda s: Ok(s + "!"))  # Rust-style
          .get_or_else("error"))    # Scala-style
```

## Pattern Matching (Python 3.10+)

Leverage Python's structural pattern matching for elegant control flow:

```python
from monadc import Option, Some, Nil, Try, Success, Failure, Result, Ok, Err

def process_user_request(user_data: dict) -> str:
    """Demonstrate pattern matching with different monad types."""
    
    # Extract user info with Option
    user_option = Option(user_data.get("name"))
    
    match user_option:
        case Some(name) if len(name) > 0:
            return f"Processing request for {name}"
        case Some(""):
            return "Name cannot be empty"
        case Nil():
            return "No user name provided"

def handle_computation_result(computation_result: Try[int]) -> str:
    """Pattern match on Try results."""
    
    match computation_result:
        case Success(value) if value > 0:
            return f"Positive result: {value}"
        case Success(0):
            return "Zero result"
        case Success(value):  # negative
            return f"Negative result: {value}"
        case Failure(ValueError() as e):
            return f"Value error: {e}"
        case Failure(ZeroDivisionError()):
            return "Division by zero!"
        case Failure(exception):
            return f"Unexpected error: {type(exception).__name__}"

def process_api_response(response: Result[dict, str]) -> str:
    """Pattern match on Result types."""
    
    match response:
        case Ok({"status": "success", "data": data}):
            return f"Success: {data}"
        case Ok({"status": status}):
            return f"Response with status: {status}"
        case Ok(data):
            return f"Got data: {data}"
        case Err(error) if "timeout" in error.lower():
            return "Request timed out - please try again"
        case Err(error):
            return f"API error: {error}"

# Usage examples
print(process_user_request({"name": "Alice"}))     # "Processing request for Alice"
print(process_user_request({"name": ""}))          # "Name cannot be empty"
print(process_user_request({}))                    # "No user name provided"

# Try pattern matching
success_computation = Try(lambda: 42)
failure_computation = Try(lambda: 1/0)

print(handle_computation_result(success_computation))  # "Positive result: 42"
print(handle_computation_result(failure_computation))  # "Division by zero!"

# Result pattern matching  
success_response = Ok({"status": "success", "data": {"user_id": 123}})
error_response = Err("Connection timeout occurred")

print(process_api_response(success_response))      # "Success: {'user_id': 123}"
print(process_api_response(error_response))        # "Request timed out - please try again"
```

### Advanced Pattern Matching

Combine pattern matching with nested structures:

```python
def analyze_nested_data(data: Option[dict]) -> str:
    """Pattern match on nested Option structures."""
    
    match data:
        case Some({"user": {"profile": {"email": str(email)}}}):
            return f"Found email: {email}"
        case Some({"user": {"profile": profile}}) if "name" in profile:
            return f"Found profile with name: {profile['name']}"
        case Some({"user": user_data}):
            return f"Found user data: {list(user_data.keys())}"
        case Some(data_dict):
            return f"Found data with keys: {list(data_dict.keys())}"
        case Nil():
            return "No data available"

# Usage
nested_data = Option({
    "user": {
        "profile": {
            "email": "alice@example.com",
            "name": "Alice"
        }
    }
})

print(analyze_nested_data(nested_data))  # "Found email: alice@example.com"
```

## Exception Handling

All monads provide both safe and unsafe operation variants:

```python
from monadc import Some, Try, Ok

# Normal methods propagate exceptions
Some("hello").map(lambda s: s.nonexistent_method())  # AttributeError

# Safe variants catch exceptions
Some("hello").map_safe(lambda s: s.nonexistent_method())  # Nil()
Ok("hello").map_safe(lambda s: s.nonexistent_method())    # Err(AttributeError)

# Try monad handles exceptions automatically
computation = Try(lambda: risky_operation())  # Success or Failure

# Available safe methods: map_safe, flat_map_safe, filter_safe, foreach_safe
```

## Interoperability

Convert between different monad types seamlessly:

```python
from monadc import Some, Ok, Right, Success

# Convert Option to Result
option_val = Some("data")
result_val = option_val.to_result("error")  # Ok("data")

# Convert Result to Either
result_val = Ok("success")
either_val = result_val.to_either()         # Right("success")

# Chain conversions
value = (Some("hello")
         .to_result("missing")              # Ok("hello")
         .map(str.upper)                    # Ok("HELLO")
         .to_either())                      # Right("HELLO")
```

## Common Patterns

Idiomatic ways to create monads from various sources:

```python
from monadc import Option, Try

# Safe function calls
config = Try(lambda: load_config_file()).to_option()  # Some(config) or Nil()

# Safe dictionary access
user_name = Option(data.get("name"))  # Some(value) or Nil()

# Safe attribute access
email = Try(lambda: user.email).to_option()  # Some(email) or Nil()

# With default values
user_name = Option(data.get("name") or "anonymous")  # Some("anonymous") if key missing

# Exception handling with context
result = Try(lambda: risky_operation())  # Success(result) or Failure(Exception)
option_result = result.to_option()       # Some(result) or Nil()
```

### Real-World Example

```python
from monadc import Option, Result, Try

def process_user_data(data):
    """Safe user data processing pipeline using multiple monads."""
    
    # Extract nested data safely using idiomatic patterns
    email_option = (Option(data.get("user"))
                   .flat_map(lambda user: Option(user.get("profile")))
                   .flat_map(lambda profile: Option(profile.get("email")))
                   .filter(lambda email: "@" in email))
    
    # Convert to Result for error context
    email_result = email_option.to_result("Missing or invalid email")
    
    # Process with exception handling
    processed = email_result.and_then(lambda email: 
        Try(lambda: email.lower().strip()).to_result("Email processing failed"))
    
    return processed.unwrap_or("no-email@example.com")

# Usage with valid data
user_data = {
    "user": {
        "profile": {
            "email": "  ALICE@EXAMPLE.COM  "
        }
    }
}

result = process_user_data(user_data)  # "alice@example.com"
result = process_user_data({})         # "no-email@example.com"
```

## Decorators

Automatically wrap function returns in monads:

### @option

Wraps return values in Option monad:

```python
from monadc import option

@option
def find_user(user_id: str) -> User:
    return database.get(user_id)  # Returns Option[User]

# Usage
user = find_user("123")  # Some(User) or Nil()
```

### @result

Wraps return values in Result monad, catching exceptions:

```python
from monadc import result

@result
def parse_int(s: str) -> int:
    return int(s)  # Ok(42) or Err(ValueError)

@result
def safe_divide(a: int, b: int) -> float:
    if b == 0:
        raise ValueError("Division by zero")
    return a / b

# Usage
result = parse_int("42")        # Ok(42)
result = parse_int("invalid")   # Err(ValueError)
result = safe_divide(10, 2)     # Ok(5.0)
result = safe_divide(10, 0)     # Err(ValueError)
```

### @try_

Wraps computations in Try monad:

```python
from monadc import try_

@try_
def risky_computation(data: str) -> float:
    return float(data) / len(data)

# Usage
result = risky_computation("123")  # Success(0.041666...)
result = risky_computation("")     # Failure(ZeroDivisionError)
```

### Decorator Chaining

Decorators work seamlessly with monad methods:

```python
from monadc import result, Option

@result
def extract_domain(email: str) -> str:
    if "@" not in email:
        raise ValueError("Invalid email")
    return email.split("@")[1]

# Chain decorated functions across monads
result = (Option("user@EXAMPLE.com")
          .map(str.lower)
          .to_result("No email")
          .and_then(extract_domain)     # Result[str, Exception]
          .map(str.upper))

print(result.unwrap_or("UNKNOWN"))  # "EXAMPLE.COM"
```

## Why use monadc?

### Benefits:
- **Comprehensive**: Four essential monads (Option, Either, Try, Result) in one library
- **Type Safety**: Full MyPy support with generic types for all monads
- **Pattern Matching**: First-class support for Python 3.10+ structural pattern matching
- **Dual APIs**: Choose between Scala-style and Rust-style methods
- **Interoperability**: Seamless conversion between monad types
- **Exception Safety**: Both safe and unsafe operation variants
- **Functional Pipelines**: Chain operations without intermediate error checks

### Integration:
- **Type hints**: Full generic type support (e.g., `Option[T]`, `Result[T, E]`)
- **Testing**: Deterministic behavior makes testing predictable
- **Performance**: Lightweight implementations with minimal overhead
- **Standards**: Follows established patterns from Scala and Rust ecosystems

## API Reference

### Common Methods (All Monads)

```python
# State checking
.is_some() / .is_ok() / .is_right() / .is_success()  # Check for success state
.is_none() / .is_err() / .is_left() / .is_failure()  # Check for empty/error state

# Transformations
.map(func)              # Transform success values
.map_safe(func)         # Transform with exception handling
.filter(predicate)      # Keep values matching condition

# Extraction (with different naming conventions)
.get()                  # Unsafe extraction (throws on empty)
.unwrap()              # Rust-style unsafe extraction
.get_or_else(default)   # Scala-style with default
.unwrap_or(default)     # Rust-style with default

# Chaining
.flat_map(func)         # Scala-style monadic bind
.and_then(func)         # Rust-style monadic bind
```

### Rust-Style Methods

Python keyword conflicts require trailing underscores:

```python
from monadc import Some, Ok

some_val = Some(5)
other = Some(10)

# Rust-style combinators
some_val.and_(other)    # Some(10) - return other if self has value
some_val.or_(other)     # Some(5)  - return self if self has value

# Same pattern works for Result
Ok("data").and_(Ok("other"))    # Ok("other")
Ok("data").or_(Ok("fallback"))  # Ok("data")
```

## Installation & Development

### Installation

```bash
pip install monadc
```

### Development

```bash
# Clone and setup
git clone https://github.com/carlyou/monadc.git
cd monadc
uv sync --dev

# Run tests
uv run pytest

# Run tests with coverage
uv run pytest --cov=monadc --cov-report=html

# Type checking
uv run mypy src/monadc
```

## Contributing

Development setup follows the instructions in CLAUDE.md. Pull requests welcome!

## Future Improvements

- **Async support**: Async variants of all monads
- **Serialization**: JSON/pickle support for all monad instances
- **Collection integration**: Better interop with Python itertools and collections
