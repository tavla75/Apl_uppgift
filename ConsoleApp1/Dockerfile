FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src

COPY ConsoleApp1.csproj ./
RUN dotnet restore ConsoleApp1.csproj

COPY . ./
RUN dotnet publish ConsoleApp1.csproj \
    --configuration Release \
    --output /app/publish \
    --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS runtime
WORKDIR /app
COPY --from=build /app/publish ./

EXPOSE 80
CMD ["sh", "-c", "dotnet ConsoleApp1.dll --urls http://0.0.0.0:${PORT:-80}"]
