Welcome to the Azure-Webjob-ServiceBus-netCore2.0 wiki!

Beta package for servicebus and webjob for .net Core 2.0 support

`<Project Sdk="Microsoft.NET.Sdk.Web">`

  `<PropertyGroup>`
    `<TargetFramework>netcoreapp2.0</TargetFramework>`
    `<UserSecretsId>aspnet-FDE-F85C6096-FC0E-4DB4-91CE-FE3E5DA4D264</UserSecretsId>`
    `<WebProject_DirectoryAccessLevelKey>0</WebProject_DirectoryAccessLevelKey>`
    `<GenerateAssemblyConfigurationAttribute>false</GenerateAssemblyConfigurationAttribute>`
    `<GenerateAssemblyDescriptionAttribute>false</GenerateAssemblyDescriptionAttribute>`
    `<GenerateAssemblyProductAttribute>false</GenerateAssemblyProductAttribute>`
    `<GenerateAssemblyTitleAttribute>false</GenerateAssemblyTitleAttribute>`
    `<GenerateAssemblyInfo>false</GenerateAssemblyInfo>`
    `<StartupObject>FDE.Program</StartupObject>`
  `</PropertyGroup>`

  `<ItemGroup>`
    `<PackageReference Include="Microsoft.AspNetCore.All" Version="2.0.5" />`
    `<PackageReference Include="Microsoft.Azure.WebJobs" Version="3.0.0-beta5" />`
    `<PackageReference Include="Microsoft.Azure.WebJobs.Extensions" Version="3.0.0-beta5" />`
    `<PackageReference Include="Microsoft.Azure.WebJobs.ServiceBus" Version="3.0.0-beta5" />`
    `<PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="2.0.2" />`
    `<PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="2.0.2" />`
    `<PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer.Design" Version="1.1.5" />`
    `<PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="2.0.2" />`
    `<PackageReference Include="Microsoft.VisualStudio.Web.CodeGeneration.Design" Version="2.0.3" />`
    `<PackageReference Include="Microsoft.VisualStudio.Web.CodeGeneration.Utils" Version="2.0.3" />`
  `</ItemGroup>`

  `<ItemGroup>`
    `<DotNetCliToolReference Include="Microsoft.Extensions.SecretManager.Tools" Version="2.0.0" />`
    `<DotNetCliToolReference Include="Microsoft.VisualStudio.Web.CodeGeneration.Tools" Version="2.0.2" />`
    `<DotNetCliToolReference Include="Microsoft.EntityFrameworkCore.Tools.DotNet" Version="2.0.1" />`
    `<DotNetCliToolReference Include="Microsoft.DotNet.Watcher.Tools" Version="2.0.1" />`
  `</ItemGroup>`

`</Project>`