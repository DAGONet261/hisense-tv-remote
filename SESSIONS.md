# SESSIONS.md — zones réservées par les sessions en cours

Règle complète : `CLAUDE.md` → « Sessions en parallèle ». En bref : avant de
modifier quoi que ce soit, ajouter sa ligne ici et l'envoyer sur `main` ;
à la fin, après fusion, retirer sa ligne.

Une zone = les fichiers ou dossiers que la session va modifier. Les fichiers
partagés (`PLAN.md`, `MAP.md`, `CLAUDE.md`, `.gitignore`, `*.csproj`,
`HisenseTvRemote.slnx`, `Resources/Theme.xaml`) ne se réservent pas : on ne
les modifie qu'au moment de fusionner.

| Sujet | Branche | Zone réservée (fichiers / dossiers) | Depuis | Par |
|---|---|---|---|---|
| Passage à .NET 10 + paquets NuGet | `maj-dotnet10` | `*.csproj`, `src/Directory.Build.*`, `.github/workflows/`, `build/`, `src/HisenseTvRemote.Core/Vidaa/` (MQTTnet) | 06/12/2026 | Claude |
