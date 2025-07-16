```bat
@echo off
color 6A
setlocal
set "ps1File=%~dp0%~n0.ps1"
echo Running %ps1File%
REM powershell -ExecutionPolicy Bypass -File "%ps1File%"
REM start "" /min powershell -WindowStyle Hidden -ExecutionPolicy Bypass -NoProfile -File "%ps1File%"
endlocal
```