## Compile
In Visual Studio 2017, open and build the solution from build\server-server-update-sync.sln.

## Run
### Option 1: with "dotnet"
1. Open a console
2. cd to **src\sync-tool\bin\<configuration>\netcoreapp2.1**
3. run **"dotnet upsync.dll"**

### Option 2: self-contained
1. Open a console
2. cd to **src\sync-tool**
3. Publish the project as a self-contained app

`dotnet publish --self-contained --runtime win-x64 --configuration Release --output bin\release\publish`

4. cd to **bin\release\publish**
5. run **upsync.exe**
