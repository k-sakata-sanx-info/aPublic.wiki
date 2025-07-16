```batch
@ECHO OFF
setlocal enabledelayedexpansion
SET "ps1file=%~1"
IF NOT EXIST "%ps1file%" EXIT /B 1
SET "outfile=%~dpn1_ps.bat"
ECHO @ECHO OFF>"%outfile%"
ECHO setlocal>>"%outfile%"
ECHO SET "X=">>"%outfile%"
FOR /F "usebackq delims=" %%L IN ("%ps1file%") DO (
    SET "line=%%L"
    SET "line=!line:"=""!"
    ECHO SET "X=%%X%% !line!">>"%outfile%"
)
ECHO powershell -Command "%%X%%" >> "%outfile%"
( echo TIMEOUT 5 ) >>"%outfile%"
ECHO "%outfile%"
TIMEOUT /T 3
endlocal
```
