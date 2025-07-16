```powershell
function X {
    Add-Type -AssemblyName System.IO.Compression.FileSystem;
    Add-Type -AssemblyName System.IO.Compression;
    $src = '%1';
    $d = [System.IO.Path]::GetDirectoryName($src);
    $f = [System.IO.Path]::GetFileName($src);
    $b = [System.IO.Path]::GetFileNameWithoutExtension($src);
    $dest = Join-Path $d ($b + '_' + (Get-Date -Format 'yyyyMMdd_HHmmss') + '.zip');
    $src;
    $dest;
    if ([System.IO.File]::Exists($src)) {
        $zip = [System.IO.Compression.ZipFile]::Open($dest, [System.IO.Compression.ZipArchiveMode]::Create);
        try　{
            [System.IO.Compression.ZipFileExtensions]::CreateEntryFromFile($zip, $src, $f)
        }　finally　{
        　$zip.Dispose()
        }
    } else {
        [System.IO.Compression.ZipFile]::CreateFromDirectory($src, $dest, [System.IO.Compression.CompressionLevel]::Optimal, $true)
    };
};
X;
```