# grpc-bridge
Various examples of using grpc.


## grpc-dotnet proxy for grpc cpp via unix socket.
This is especially useful for proxying grpc cpp on windows. grpc cpp (core) does not support windows cert store, but grpc-dotnet/asp.net does. So using grpc-dotnet with tls as a proxy is a natual choice.

The example has grpc cpp app listens on a unix socket, and asp.net kestrel server routes all http request to the unix socket.

### requirements
* grpc cpp
* dotnet 
### build
```
cmake . -B build
cmake --build build 
```

### gRPC Rust codegen tools

Install the pinned `protoc` and `protoc-gen-rust-grpc` binaries locally:

```
cmake -P cmake/install-grpc-rust-tools.cmake
```

The tools are installed in `.tools/grpc-rust/bin`. The `grpc-tests` build
script uses this fixed repository-local path, so no `PATH` changes are needed.

### FlatBuffers compiler

Before building the Rust FlatBuffers example, install the matching `flatc`
release and set `FLATC_PATH` in your shell. The installer verifies the release
archive's SHA-256 and keeps the compiler in `.tools/flatc/`.

```powershell
cmake -P cmake/install-flatc.cmake
$env:FLATC_PATH = Get-Content .tools/flatc/path.txt
```

In Bash, use `export FLATC_PATH="$(cat .tools/flatc/path.txt)"` after running
the installer. Set `FLATC_PATH` before configuring CMake to use the same
compiler for C++ code generation; otherwise CMake uses vcpkg's `flatc`.

### Run example
```ps1
# start the server on unix socket
.\build\examples\helloworld\Debug\greeter_server.exe
# start asp.net proxy
dotnet run --project .\src\greeter_server\greeter_server.csproj
# make a request to the proxy
dotnet run --project .\src\greeter_client\greeter_client.csproj
```