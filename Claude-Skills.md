Descripción general
claude-red Es una biblioteca especializada de habilidades de seguridad ofensiva para el sistema laude Skills, Cada habilidad  es un skill.md  archivo
estructurado que prepara a Claude con una metodologia de nivel experto
para una superficie de ataque específica-- desde SQLi  hasta shellcode, evasión de EDR para explotar el desarrollo.
#github/flujos de trabajo
 .github/flujos de trabajo
 . github/flujos de trabajo 
 Habilidades
            Vista previa
            nombre directorio activo ofensivo
                   Metodología de ataque de Active Directory para
                   interacciones con equipos rojos de la red interna, Cubre
                   reconocimiento (BloodHound, PowerView, ADExplorer),
                   abuso de credenciales (Kerberoasting, ASREProasting, NTLM
                   relay, envejecimiento LLMNR/NBT-NS))
---
nombre:directorio activo ofensivo
descripción: "Metodología de ataque de Active Directory para interacciones con ents. Covers reconnaissance (BloodHound, PowerView, ADExplorer), credential abuse (Kerberoasting, ASREProasting, NTLM relay, LLMNR/NBT-NS poisoning), privilege escalation (ACL abuse, GPO abuse, unconstrained/constrained delegation), lateral movement (Pass-the-Hash, Pass-the-Ticket, Overpass-the-Hash, WMI/WinRM/PsExec), persistence (Golden/Silver/Diamond Tickets, DCSync, DCShadow, AdminSDHolder, Skeleton Key), forest trust attacks, ADCS abuse (ESC1-ESC15), and modern MDI/Defender for Identity evasion. Use when assessing on-prem AD, hybrid AD/Entra ID environments, or ADCS deployments."

      ## Reconocimiento


      ### Colección BloodHound
                    ```powershell
# Domain enumeration without binaries
$d = [System.DirectoryServices.ActiveDirectory.Domain]::GetCurrentDomain()
Get-DomainUser -SPN | Select samaccountname,serviceprincipalname
Get-DomainComputer -Unconstrained
Get-DomainGPO | ?{$_.gpcmachineextensionnames -match "Restricted Groups"}
Get-DomainObjectAcl -Identity 'Domain Admins' -ResolveGUIDs |
  ?{$_.ActiveDirectoryRights -match 'WriteDacl|GenericAll|WriteOwner'}
  ADExplorer.exe → File → Crea
             #nombre": "claude-rojo",
             versión": "0.3.0",
             licencia": "MIT",
             página de inicio": "https://github.com/SnailSploit/claude-red",
             categorías": {
              "directorio activo": [
                "directorio activo ofensivo",
                "ofensivo-netexec"
              ]  
             }