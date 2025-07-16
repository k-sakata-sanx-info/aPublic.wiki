```powershell
function TextBridge {
    param (
        [string]$FilePath
    )
    if (-not (Test-Path $FilePath)) {
        return
    }
    $dir = [System.IO.Path]::GetDirectoryName($FilePath)
    $ext = [System.IO.Path]::GetExtension($FilePath).ToLower()
    $base = [System.IO.Path]::GetFileNameWithoutExtension($FilePath)
    if ($ext -eq ".txt") {
        $lines = Get-Content $FilePath
        if ($lines.Count -lt 2) {
            return
        }
        $originalName = $lines[0]
        $base64 = $lines[1]
        try {
            $bytes = [Convert]::FromBase64String($base64)
        } catch {
            return
        }
        $outPath = Join-Path $dir $originalName
        [System.IO.File]::WriteAllBytes($outPath, $bytes)
        Write-Host "$outPath"
    }
    else {
        $bytes = [System.IO.File]::ReadAllBytes($FilePath)
        $base64 = [Convert]::ToBase64String($bytes)
        $filename = [System.IO.Path]::GetFileName($FilePath)
        $content = @($filename, $base64)
        $outPath = Join-Path $dir "$base.txt"
        $content | Set-Content $outPath
        Write-Host "$outPath"
    }
}
```