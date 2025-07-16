```bat
@echo off
color 6A
setlocal
set "ps1File=%~dp0%~n0.ps1"
echo Running %ps1File%
powershell -ExecutionPolicy Bypass -File "%ps1File%"
endlocal
```