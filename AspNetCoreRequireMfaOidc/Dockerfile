FROM mcr.microsoft.com/dotnet/sdk:9.0 AS dotnet
WORKDIR /src
COPY "./AspNetCoreRequireMfaOidc/AspNetCoreRequireMfaOidc.csproj" "./AspNetCoreRequireMfaOidc/AspNetCoreRequireMfaOidc.csproj"
RUN dotnet restore "./AspNetCoreRequireMfaOidc/AspNetCoreRequireMfaOidc.csproj"
COPY "./AspNetCoreRequireMfaOidc" "./AspNetCoreRequireMfaOidc"
RUN dotnet publish "./AspNetCoreRequireMfaOidc/AspNetCoreRequireMfaOidc.csproj" -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS final
WORKDIR /app
EXPOSE 80
EXPOSE 443
COPY --from=dotnet "/app/publish" "."
COPY --from=dotnet "/src/AspNetCoreRequireMfaOidc/wwwroot" "./wwwroot"
ENTRYPOINT ["dotnet", "AspNetCoreRequireMfaOidc.dll"]
