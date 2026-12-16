# ashprenger/json

Header-only JSON library of `ashprenger`: DOM parser (`json::object`, `json::value`), streaming SAX parser,
writing/dumping, conversions into containers and structures, JSON Pointer, Merge Patch.

The JSON headers depend on `ashprenger/containers/unordered_map.hpp` from the
[ashprenger/containers](https://github.com/ashprenger/containers) repository. It is included as the git submodule
`external/containers`; if the submodule is not checked out, CMake fetches it with `FetchContent`.

## Clone

```sh
git clone --recurse-submodules https://github.com/ashprenger/json.git
```

## CMake

```cmake
find_package(ashprenger-json 0.1 CONFIG REQUIRED)
target_link_libraries(app PRIVATE ashprenger::json)
```

The package config finds `ashprenger-containers` as a dependency (install the containers repository into the same prefix,
or add the submodule with `add_subdirectory`).

## Build and test

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
```

## Documentation

- [json.md](docs/json.md)

## License

MIT — see [LICENSE](LICENSE).

## Author

Alexander Shprenger <alexander@shprenger.com>
