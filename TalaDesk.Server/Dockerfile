FROM  mcr.microsoft.com/dotnet/sdk:10.0 as build

WORKDIR /src

COPY . .

RUN dotnet publish TalaDesk.Server/TalaDesk.Server.csproj -c Release -o out


FROM mcr.microsoft.com/dotnet/aspnet:10.0

WORKDIR /app

COPY --from=build /src/out ./

USER $APP_UID

ENTRYPOINT ["dotnet", "TalaDesk.Server.dll"]



