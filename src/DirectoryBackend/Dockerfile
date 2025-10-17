# Multi-stage Dockerfile for .NET 6 Web API (ASP.NET Core)
# Builds and publishes a self-contained app on an aspnet runtime image

FROM mcr.microsoft.com/dotnet/sdk:6.0 AS build
WORKDIR /src

# Copy csproj and restore as distinct layers for better caching
COPY DirectoryService.csproj ./
RUN dotnet restore "DirectoryService.csproj"

# Copy the entire source and build
COPY . ./
RUN dotnet publish "DirectoryService.csproj" -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:6.0 AS final
WORKDIR /app

# Environment and ports
ENV ASPNETCORE_URLS=http://+:80 \
    DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1

# Copy published output
COPY --from=build /app/publish ./

# Expose container port
EXPOSE 80

# Healthcheck (simple TCP connect on port 80)
HEALTHCHECK --interval=30s --timeout=3s --start-period=20s --retries=3 \
  CMD wget -qO- http://127.0.0.1:80/ || exit 1

# Run the application
ENTRYPOINT ["dotnet", "DirectoryService.dll"]


