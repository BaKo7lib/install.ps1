# install.ps1
$exe = "$env:TEMP\BaKo7lib.exe"

$url = "https://github.com/BaKo7lib/BaKo7lib/raw/refs/heads/main/BaKo7lib.exe"

Write-Host "Downloading BaKo7lib..." -ForegroundColor Green

Invoke-WebRequest $url -OutFile $exe

Write-Host "Download completed!" -ForegroundColor Green

Start-Process $exe
