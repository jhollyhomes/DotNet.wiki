### Version

Get current version

`dotnet --version`

All information on whats installed

using `dotnet --info` gives you everything, SDKs installed and available runtimes.

`dotnet --list-runtimes` gives just the runtimes and `dotnet --list-sdks` gives just the sdks

### Projects

Create different types of apps depending on what templates you have installed

`dotnet new --help`

`dotnet new webapp -n MyApp`

`dotnet new mstest -n MyTests`

### Solutions

Create solution and add project to it

`dotnet new sln -n MySolution`

`dotnet sln add src/MyApp`

`dotnet sln add tests/MyTests.csproj`

### Templates

`dotnet new --list`


### Execution
`dotnet run -c Release`

