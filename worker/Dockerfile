FROM mcr.microsoft.com/dotnet/sdk:7.0 as base

WORKDIR /app
COPY Worker.csproj .
RUN dotnet restore Worker.csproj

COPY . .
RUN dotnet publish Worker.csproj -c Release -o out --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:7.0 as runtime
COPY --from=base /app/out ./
ENTRYPOINT ["dotnet", "Worker.dll"]
