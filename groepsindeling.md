# Groeps- en projectfiches

### Toegewezen Smith-scope

| Onderdeel      | Waarde                 |
| -------------- | ---------------------- |
| Proxmox-pool   | `<network-experience>` |
| VMID-range     | `<600-700>`            |
| Netwerk/VLAN   | `<20>`                 |
| Subnet         | `<10.21.0.0/16>`       |
| DNS-domein     | `<10.21.0.1>`          |
| vCPU-budget    | `<24>`                 |
| RAM-budget     | `<140Gb>`              |
| Diskbudget     | `<1T>`                 |
| Back-upvenster | `<AFSPRAAK>`           |

## Groep 1 - Minecraft Community Platform

### Identiteit

| Veld                          | Waarde                                                    |
| ----------------------------- | --------------------------------------------------------- |
| Groepsnummer en naam          | Groep 1                                                   |
| Project                       | [Minecraft Community Platform](projecten/01-minecraft-community.md) |
| Repository                    | [Minecraft-Server-network-experience-2627](https://github.com/HengdaLin/Minecraft-Server-network-experience-2627)                                                   |


### Studenten

| Naam   | Primaire rol | GitHub-gebruiker |
| ------ | ------------ | ---------------- |
| Bram   | `builder & admin`      | [BramDeBevere](https://github.com/BramDeBevere)       |
| Kevin  | `Spawn & VM & testing`      | [KevinBakeland](https://github.com/KevinBakeland)       |
| Xander | `chunky plugin & testing`      | [Sha88y](https://github.com/Sha88y)       |
| Hengda | `Plugins & Permissions`      | [HengdaLin](https://github.com/HengdaLin)       |
| Miel   | `Proxmox Server & Pterodactyl & testing`      | [Miel-Villyn](https://github.com/Miel-VIllyn)       |

> Rollen zijn verantwoordelijkheden, geen taakmuren. Iedereen moet het totaalontwerp kunnen uitleggen.

### VM

|   VMID | Naam     | Functie     | IP-adres |  vCPU |    RAM |   Disk | Eigenaar | Proxmox Server |
| -----: | -------- | ----------- | -------- | ----: | -----: | -----: | -------- | ----- |
| `666` | `MinecraftT` | `MC Server` | `10.20.203.28`   | `6` | `23.44` | `100` | `Leroy` | `sati` |


---

## Groep 2 - n8n Automation Hub

### Identiteit

| Veld                          | Waarde                                                                                                                   |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Groepsnummer en naam          | Groep 2                                                                                                                  |
| Project                       | [n8n Automation Hub](02-n8n-automation-hub.md)                                                                           |
| Repository                    | [https://github.com/EwoudBoutje/network-experience-2627-n8n](https://github.com/EwoudBoutje/network-experience-2627-n8n) |

### Studenten

| Naam               | Primaire rol | GitHub-gebruiker                              |
| ------------------ | ------------ | --------------------------------------------- |
| Ewoud Bouttelisier | `Developer`  | [EwoudBoutje](https://github.com/EwoudBoutje) |

> Rollen zijn verantwoordelijkheden, geen taakmuren. Iedereen moet het totaalontwerp kunnen uitleggen.

### VM

|  VMID | Naam                 | Functie      | IP-adres |      vCPU |  RAM | Disk | Eigenaar |
| ----: | -------------------- | ------------ | -------- | --------: | ---: | ---: | -------- |
| `601` | `n8n-automation-hub` | `n8n hosten` | `<IP>`   | `2 cores` | `16` | `75` | `Ewoud`  |

---

## Groep 3 - LAN-party van A tot Z

### Identiteit

| Veld                          | Waarde                                                            |
| ----------------------------- | ----------------------------------------------------------------- |
| Groepsnummer en naam          | Groep 3                                                           |
| Project                       | [LAN-party van A tot Z](03-lan-party.md)                          |
| Repository                    | [repository](https://github.com/kyell182/project-3---lanparty-26) |

### Studenten

| Naam  | Primaire rol              | GitHub-gebruiker                                      |
| ----- | ------------------------- | ----------------------------------------------------- |
| Kyell | `<planning & retro>`      | [Kyell182](https://github.com/Kyell182)               |
| Jason | `<planning & location>`   | [JasonDeSmet2025](https://github.com/JasonDeSmet2025) |
| Jules | `<planning @ boardgames>` | [JulesDeclercq](https://github.com/JulesDeclercq)     |

> Rollen zijn verantwoordelijkheden, geen taakmuren. Iedereen moet het totaalontwerp kunnen uitleggen.

### Workloads

|   VMID | Naam     | Functie     | IP-adres |  vCPU |    RAM |   Disk | Eigenaar |
| -----: | -------- | ----------- | -------- | ----: | -----: | -----: | -------- |
| `<ID>` | `<NAAM>` | `<FUNCTIE>` | `<IP>`   | `<N>` | `<GB>` | `<GB>` | `<NAAM>` |

---

## Groep 4 - Network operations center

### Identiteit

| Veld                          | Waarde                                                    |
| ----------------------------- | --------------------------------------------------------- |
| Groepsnummer en naam          | Groep 4                                                   |
| Project                       | [Network operations center](projecten/04-network-operations-center.md) |
| Repository                    | [Monitoring](https://github.com/Jschacht06/monitoring) |


### Studenten

| Naam   | Primaire rol | GitHub-gebruiker |
| ------ | ------------ | ---------------- |
| Juha   | `Data verameling opzetten`      | [Jschacht06](https://github.com/Jschacht06)       |
| Arthur  | `Dashboard voor data maken`      | [Arthur-Brassaert](https://github.com/Arthur-Brassaert)       |

> Rollen zijn verantwoordelijkheden, geen taakmuren. Iedereen moet het totaalontwerp kunnen uitleggen.

### VM

|   CTID | Naam     | Functie     | IP-adres |  Cores |    RAM |   Disk | Eigenaar | Proxmox Server |
| -----: | -------- | ----------- | -------- | ----: | -----: | -----: | -------- | ----- |
| `667` | `noc-core` | `NOC data collector` | `10.20.249.33/16`   | `2` | `4 GiB` | `32 GiB` | `Juha` | `smith` |
| `668` | `noc-logs` | `NOC log collector en dashboard host` | `10.20.253.157/16`   | `2` | `2 GiB` | `30 GiB` | `Arthur` | `smith` |


---

## Groep 6 - Cyber Range CTF

### Identiteit

| Veld                          | Waarde                                                                                                                   |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Groepsnummer en naam          | Groep 6                                                                                                                  |
| Project                       | [Cyber Range CTF](06-cyber-range-ctf.md)                                                                                 |
| Repository                    | [https://github.com/JulesDeclercq/CyberRangeCTF](https://github.com/JulesDeclercq/CyberRangeCTF)                         |

### Studenten

| Naam           | Primaire rol | GitHub-gebruiker                                  |
| -------------- | ------------ | ------------------------------------------------- |
| Simon Moyaert  | `Developer`  | [simonheja](https://github.com/simonheja)         |
| Jules Declercq | `Developer`  | [JulesDeclercq](https://github.com/JulesDeclercq) |

> Rollen zijn verantwoordelijkheden, geen taakmuren. Iedereen moet het totaalontwerp kunnen uitleggen.

### VM

|  VMID | Naam              | Functie      | IP-adres |      vCPU |  RAM | Disk | Eigenaar |
| ----: | ----------------- | ------------ | -------- | --------: | ---: | ---: | -------- |
| `650` | `cyber-range-ctf` | `ctf hosten` | `10.20.238.211 (https://cyberrange.ctf)`   | `2 cores` | `8`  | `16` | `Simon`  |

---

## Groep 8 - Game Server as a Service

### Identiteit

| Veld                          | Waarde                                                     |
| ----------------------------- | ---------------------------------------------------------- |
| Groepsnummer en naam          | Groep 8                                                    |
| Project                       | [Game Server as a Service](08-game-server-platform.md)     |
| Repository                    | [stuff](https://github.com/HengdaLin/Minecraft-Server-network-experience-2627) |
| Product owner / opdrachtgever | `Mathieu Leroy`                                            |

### Studenten

| Naam  | Primaire rol | GitHub-gebruiker |
| ----- | ------------ | ---------------- |
| Jamie | `lead`       | `JollyJones101`  |

> Rollen zijn verantwoordelijkheden, geen taakmuren. Iedereen moet het totaalontwerp kunnen uitleggen.

### VM

|   VMID | Naam     | Functie     | IP-adres |  vCPU |    RAM |   Disk | Eigenaar |
| -----: | -------- | ----------- | -------- | ----: | -----: | -----: | -------- |
| `<ID>` | `<NAAM>` | `<FUNCTIE>` | `<IP>`   | `<N>` | `<GB>` | `<GB>` | `<NAAM>` |


---

## Groep 9 - Studentencloud

### Identiteit

| Veld                          | Waarde                                                                  |
| ----------------------------- | ----------------------------------------------------------------------- |
| Groepsnummer en naam          | Groep 9                                                                 |
| Project                       | [Studentencloud](09-studentencloud.md)                                  |
| Repository                    | [https://github.com/Maxime-00/StudentCloud](https://github.com/Maxime-00/StudentCloud) |
| Product owner / opdrachtgever | `Mathieu Leroy`                                                         |                      

### Studenten

| Naam    | Primaire rol                         | GitHub-gebruiker |
| ------- | ------------------------------------- | ---------------- |
| Michiel | `Architect & Project Lead`            | [AtomicXYZ](https://github.com/AtomicXYZ) |
| Thorben | `Applicatiespecialist`                | [ThorbenAndries](https://github.com/ThorbenAndries) |
| Maxime  | `Security, Privacy & Backup Engineer` | [Maxime-00](https://github.com/Maxime-00) |
| Timo    | `Systeem- & Netwerkbeheerder`         | [TimoPlts](https://github.com/TimoPlts) |

> Rollen zijn verantwoordelijkheden, geen taakmuren. Iedereen moet het totaalontwerp kunnen uitleggen.

### Workloads

| VMID | Naam            | Functie                                   | IP-adres        | vCPU | RAM   | Disk          | Eigenaar |
| ---: | --------------- | ----------------------------------------- | --------------- | ---: | ----: | ------------- | -------- |
| `670` | `studentencloud` | `Studentencloud / filesharingplatform`   | `10.20.254.141` | `2`  | `4 GB` | `32 GB + 200 GB` | `Timo` |

### Verantwoordelijkheden

| Onderdeel                    | Primair   | Back-up   | Runbook |
| ---------------------------- | --------- | --------- | ------- |
| Platform en deployment       | `Thorben` | `Timo`    | `<LINK>` |
| Netwerk en security          | `Timo`    | `Maxime`  | `<LINK>` |
| Applicatie en gebruikers     | `Thorben` | `Michiel` | `<LINK>` |
| Monitoring en herstel        | `Maxime`  | `Timo`    | `<LINK>` |
| Communicatie en documentatie | `Michiel` | `Thorben` | `<LINK>` |

---

## Groep 11 - Authentik Netbird
### Identiteit

| Veld                          | Waarde                                                    |
| ----------------------------- | --------------------------------------------------------- |
| Groepsnummer en naam          | Groep 10                                                  |
| Project                       | [Authentik-Netbird](projecten/11-Netbird-Authentik.md) |
| Repository                    | [Netbird-Authentik-network-experience-2627](https://github.com/HengdaLin/Netbird-Authentik-network-experience-2627)                                                   |


### Studenten

| Naam   | Primaire rol | GitHub-gebruiker |
| ------ | ------------ | ---------------- |
| Hengda | `Proxmox & VM's & Tailscale Install/Setup `      | [HengdaLin](https://github.com/HengdaLin)       |
| Jamie   | `Netbird & Authentik Install`      | [JollyJones101](https://github.com/JollyJones101)       |

> Rollen zijn verantwoordelijkheden, geen taakmuren. Iedereen moet het totaalontwerp kunnen uitleggen.

### VM

|   VMID | Naam     | Functie     | IP-adres |  vCPU |    RAM |   Disk | Eigenaar | Notes |
| -----: | -------- | ----------- | -------- | ----: | -----: | -----: | -------- | ------|
| `101` | `Authentik` | `Authentik services` | `10.50.0.10`   | `2` | `1.50/3.00` | `20` | `HengdaLin` | `Draait op Laptop Thuis Netwerk bereikbaar via Tailscale` |
| `102` | `Netbird` | `Netbird services` | `10.50.0.11`   | `2` | `1.00/2.00` | `20` | `HengdaLin` | `Draait op Laptop Thuis Netwerk bereikbaar via Tailscale` |

---

## Groep / - JBOD storage server

### Identiteit

| Veld                          | Waarde                                                    |
| ----------------------------- | --------------------------------------------------------- |
| Groepsnummer en naam          | Groep /                                                   |
| Project                       | / |
| Repository                    | [network-experience-storage-server](https://github.com/Arthur-Brassaert/network-experience-storage-server) |


### Studenten

| Naam   | Primaire rol | GitHub-gebruiker |
| ------ | ------------ | ---------------- |
| Arthur  | `Storage server opzetten`      | [Arthur-Brassaert](https://github.com/Arthur-Brassaert)       |

> Rollen zijn verantwoordelijkheden, geen taakmuren. Iedereen moet het totaalontwerp kunnen uitleggen.

### VM

|   VMID | Naam     | Functie     | IP-adres |  vCPU |    RAM |   Disk | Eigenaar | Proxmox Server |
| -----: | -------- | ----------- | -------- | ----: | -----: | -----: | -------- | ----- |
| `100` | `noc-core` | `NOC data collector` | `10.21.1.33/16`   | `4` | `8 GiB` | `32 GiB` | `root` | `wither (https://10.21.1.30:8006/)` |


---