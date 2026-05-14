# POWERSHELL-AND-CMD-UTILS

- encontrar archivos a partir de una hor ej 16:00 powershell

$desde=(Get-Date).Date.AddHours(16); Get-PSDrive -PSProvider FileSystem | ForEach-Object { Get-ChildItem -LiteralPath $_.Root -Recurse -File -Force -ErrorAction SilentlyContinue | Where-Object { ($_.CreationTime -ge $desde -or $_.LastWriteTime -ge $desde) -and $_.FullName -notmatch '\\Windows\\|\\Program Files\\|\\Program Files \(x86\)\\|\\AppData\\' } } | Sort-Object LastWriteTime -Descending | Select-Object CreationTime, LastWriteTime, @{Name="MB";Expression={[math]::Round($_.Length/1MB,2)}}, FullName | Format-Table -AutoSize -Wrap

- acceder a la bios

shutdown /r /fw /t 0

