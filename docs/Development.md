# How to run

```ps1
# run cpp uds server
.\build\examples\helloworld\Debug\greeter_server.exe
# run csharp proxy server
dotnet run --project .\src\greeter_server\greeter_server.csproj
# run csharp client sending request to proxy server.
dotnet run --project .\src\greeter_client\greeter_client.csproj
```
