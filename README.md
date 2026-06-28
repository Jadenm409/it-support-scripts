# IT Support Scripts

## Overview
A collection of PowerShell and Bash scripts I've built to automate 
common IT support tasks — things I found myself doing manually and 
decided to script out.

## Environment
- **PowerShell:** Windows 11 Pro
- **Bash:** Kali Linux 2024.2 / macOS Ventura 13.6

## PowerShell Scripts

### System Info Gather
Pulls key system information from a local or remote machine for 
triage and documentation.
```powershell
$info = [PSCustomObject]@{
    Hostname    = $env:COMPUTERNAME
    OS          = (Get-WmiObject Win32_OperatingSystem).Caption
    IP          = (Get-NetIPAddress -AddressFamily IPv4 | 
                  Where-Object { $_.IPAddress -notlike '127*' }).IPAddress
    RAM_GB      = [math]::Round((Get-WmiObject Win32_ComputerSystem).TotalPhysicalMemory/1GB,2)
    Disk_Free   = [math]::Round((Get-PSDrive C).Free/1GB,2)
    Last_Boot   = (Get-WmiObject Win32_OperatingSystem).LastBootUpTime
}
$info | Format-List
```

### Network Connectivity Check
Quick script to test connectivity to common endpoints and log results.
```powershell
$targets = @("8.8.8.8", "1.1.1.1", "google.com", "microsoft.com")
foreach ($target in $targets) {
    $result = Test-Connection -ComputerName $target -Count 2 -Quiet
    Write-Host "$target - $(if($result){'Online'}else{'Unreachable'})"
}
```

### Disk Space Report
Checks all drives and flags anything under 20% free space.
```powershell
Get-PSDrive -PSProvider FileSystem | ForEach-Object {
    $free = [math]::Round($_.Free/1GB,2)
    $used = [math]::Round($_.Used/1GB,2)
    $total = $free + $used
    $pct = [math]::Round(($free/$total)*100,1)
    Write-Host "Drive $($_.Name): $free GB free ($pct% available)"
    if ($pct -lt 20) { Write-Host "  WARNING: Low disk space" -ForegroundColor Red }
}
```

## Bash Scripts

### Network Scanner
Quick sweep of the local subnet to see what's online.
```bash
#!/bin/bash
echo "Scanning network..."
for i in $(seq 1 254); do
    ping -c 1 -W 1 192.168.1.$i &> /dev/null && \
    echo "192.168.1.$i is UP"
done
echo "Scan complete."
```

### System Health Check
```bash
#!/bin/bash
echo "=== System Health ==="
echo "Hostname: $(hostname)"
echo "Uptime: $(uptime -p)"
echo "Disk Usage:"
df -h | grep -v tmpfs
echo "Memory:"
free -h
echo "Top 5 Processes by CPU:"
ps aux --sort=-%cpu | head -6
```

## What I'm Still Learning
- More advanced PowerShell for Active Directory automation
- Scheduling scripts with Task Scheduler and cron jobs
- Working toward automating common help desk workflows
