<#
.SYNOPSIS
    Generates synthetic failed authentication JSON events stamped with current UTC timestamps
    for testing Splunk brute-force detection alerts.
#>

param(
    [int]$EventCount = 6,
    [string]$SourceIP = "192.168.10.45",
    [string]$TargetUser = "admin",
    [string]$OutputFile = ".\soc_auth_logs_batch_$(Get-Date -Format 'yyyyMMdd_HHmmss').json"
)

$now = (Get-Date).ToUniversalTime().ToString("yyyy-MM-ddTHH:mm:ssZ")

$events = 1..$EventCount | ForEach-Object {
    [PSCustomObject]@{
        timestamp   = $now
        host        = "WIN-DC01"
        event_id    = 4625
        status      = "failed"
        user        = $TargetUser
        src_ip      = $SourceIP
        auth_method = "NTLM"
        reason      = "bad_password"
    } | ConvertTo-Json -Compress
}

$events | Set-Content -Path $OutputFile -Encoding utf8
Write-Host "Generated $EventCount failed login events in $OutputFile (UTC: $now)" -ForegroundColor Green