```powershell
function TextBridge {
    param (
        [string]$FilePath
    );

    if (-not [System.IO.Path]::IsPathRooted($FilePath)) {
        $FilePath = Join-Path $PWD $FilePath
    };
    $FilePath = [System.IO.Path]::GetFullPath($FilePath);

    if (-not (Test-Path $FilePath)) {
        Write-Host ファイルが見つかりません: $FilePath;
        return
    }

    $dir      = [System.IO.Path]::GetDirectoryName($FilePath);
    $fileName = [System.IO.Path]::GetFileName($FilePath);
    $isTxt    = $fileName.ToLower().EndsWith('.txt');

    if ($isTxt) {
        $baseName = $fileName.Substring(0, $fileName.Length - 4);
        $lines = Get-Content $FilePath;

        if ($lines.Count -lt 1) {
            Write-Host ファイル内容が不正です（Base64行がありません）;
            return
        }

        $base64 = $lines[0];
        try {
            $bytes = [Convert]::FromBase64String($base64)
        } catch {
            Write-Host Base64 変換に失敗しました;
            return
        };
        $outPath = Join-Path $dir $baseName;
        [System.IO.File]::WriteAllBytes($outPath, $bytes);
        Write-Host 復元完了: $outPath;
    }
    else {
        try {
            $bytes = [System.IO.File]::ReadAllBytes($FilePath)
        } catch {
            Write-Host ファイル読み込みに失敗しました: $FilePath;
            return
        };
        $base64 = [Convert]::ToBase64String($bytes);
        $content = @($base64, $fileName);
        $outPath = Join-Path $dir ($fileName + '.txt');
        Set-Content -Path $outPath -Value $content;
        Write-Host 変換完了: $outPath;
    };
};
TextBridge '%1';
```