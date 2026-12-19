# Working on dotnet-pdb-analysis

Keep PDB processing in `PdbAnalysis` and command-line behaviour in `PdbAnalysis.App`. Add regression cases in `PdbAnalysis.Test`.

Run these checks from the repository root.

```sh
nix develop -c dotnet build
nix develop -c dotnet test
```
