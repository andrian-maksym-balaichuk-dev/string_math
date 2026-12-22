![string_math — expression evaluation](cover.svg)

**Evaluate typed expressions in C++23.** Bind variables, register an operator with its own precedence and associativity, or explore fixed-capacity evaluation at compile time.

[Run the demo](#run-the-demo) · [Build and test](#build-and-test) · [Public header](include/string_math/string_math.hpp) · [Example source](src/main.cpp)

## Run the demo

The [interactive calculator](src/main.cpp) sets `a` to 5 and registers `avg` as a left-associative infix operator. Try these expressions one per line.

| Expression | Result | What it exercises |
|---|---:|---|
| `1+2` | 3 | Integer arithmetic |
| `{a}*4` | 20 | A value supplied by the host |
| `8 avg 4` | 6 | A custom binary operator |

## Use the calculator

```cpp
#include <iostream>
#include <string_math/builtin/default_math.hpp>
#include <string_math/string_math.hpp>

int main()
{
    string_math::Calculator calculator(string_math::builtin::default_math_context());
    calculator.set_value("a", 5);
    const auto result = calculator.evaluate("{a}*4");
    std::cout << result.to_string() << '\n';
}
```

The demo catches evaluation exceptions so that an invalid expression does not end the session. Enter a blank line to exit.

## Build and test

Use CMake 3.20+ and a C++23 compiler. Clone with submodules to include [function_wrapper](https://github.com/andrian-maksym-balaichuk-dev/function_wrapper). If its source tree is absent, CMake looks for an installed `fw` package.

```sh
git clone --recurse-submodules https://github.com/andrian-maksym-balaichuk-dev/string_math.git
cd string_math
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DSTRING_MATH_BUILD_TESTS=ON -DSTRING_MATH_BUILD_EXAMPLES=ON
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
./build/string_math_demo
```

The last command assumes a single-configuration generator. Multi-configuration builds typically place the executable in `build/Release/`.

For an existing CMake project, add this source directory with `add_subdirectory` and link your target against `string_math::string_math`. The interface target carries the include path, language requirement and dependency.

## Inside the library

- [Calculator](include/string_math/calculator.hpp) provides the runtime entry point.
- [Default math](include/string_math/builtin/default_math.hpp) supplies the built-in context.
- [Static context](include/string_math/internal/context/static_context.hpp) holds the compile-time definitions.
- [FixedVector](include/string_math/internal/support/fixed_vector.hpp) stores a bounded number of elements for constant evaluation.

## Agent skills

This repository uses [cpp-skills](https://github.com/andrian-maksym-balaichuk-dev/cpp-skills). Coding agents follow the rule in [AGENTS.md](AGENTS.md).
