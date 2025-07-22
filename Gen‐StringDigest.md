```powershell
function Gen-StringDigest {
    param (
        [string]$InputString,
        [string]$Salt,
        [int]$Length = 16
    );
    $excludeChars = @(
        'O','0','l','1','I','S','B','5','8',
        'Z','2','G','6','q','g','C','E','F','U','V',
        'n','m','3','7','X','r','t'
    );
    $base64 = [Convert]::ToBase64String([System.Security.Cryptography.SHA512]::Create().ComputeHash([System.Text.Encoding]::UTF8.GetBytes($Salt + '::' + $InputString)));
    $filtered = ($base64 -split '') | Where-Object {$_ -match '[a-zA-Z0-9]' -and $_ -notin $excludeChars;};
    while ($filtered.Count -lt $Length) { $filtered += $filtered; };
    $password = (($filtered | Select-Object -First ($Length - 1)) -join '') + '#';
    return $password;
}
```