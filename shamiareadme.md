That error is because you used the **IP address**. WinRM will not use default authentication against an IP unless the host is in TrustedHosts or you use HTTPS.

Use the hostname instead, which lets it use Kerberos:

```powershell
Enter-PSSession -ComputerName CLIENT01
```

No `-Credential` needed either, because you are already logged in as `spr320\Administrator` on DC01.

The prompt should change to `[CLIENT01]: PS ...`.

## If the hostname also fails

Then add the host to the trusted list and retry with the IP:

```powershell
Set-Item WSMan:\localhost\Client\TrustedHosts -Value "192.168.56.11" -Force
```

```powershell
Enter-PSSession -ComputerName 192.168.56.11 -Credential spr320\Administrator
```

Once the `[CLIENT01]:` prompt appears, run.

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
Import-Module "C:\AtomicRedTeam\invoke-atomicredteam\Invoke-AtomicRedTeam.psd1" -Force
Invoke-AtomicTest T1218.010 -TestNumbers 3
```

> **SCREENSHOT — figure 17 — `fig17_remote_execution`**

Then `Exit-PSSession`.
