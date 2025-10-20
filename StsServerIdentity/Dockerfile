FROM mcr.microsoft.com/dotnet/sdk:9.0 AS dotnet
WORKDIR /src
COPY "./StsServerIdentity/IdentityProvider.csproj" "./StsServerIdentity/IdentityProvider.csproj"
RUN dotnet restore "./StsServerIdentity/IdentityProvider.csproj"
COPY "./StsServerIdentity" "./StsServerIdentity"
RUN dotnet publish "./StsServerIdentity/IdentityProvider.csproj" -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS final
WORKDIR /app
EXPOSE 80
EXPOSE 443
COPY --from=dotnet "/app/publish" "."
COPY --from=dotnet "/src/StsServerIdentity/wwwroot" "./wwwroot"
ENTRYPOINT ["dotnet", "IdentityProvider.dll"]
