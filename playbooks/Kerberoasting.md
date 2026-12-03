# Kerberoasting

## Detekce
| ID Pravidla | Kde detekováno | Log | Detekovaná akce |
|-------------|----------------|-----|-----------------|
| 110011 | Domain Controller (DC) | Windows Security event | DC byl požádán o vydání TGS service ticket se slabou šifrou (RC4, DES) |
| 110012 | Domain Controller (DC) | Windows Security event | DC byl požádán o vydání TGS service ticket pro honeypot účet |

### Další indikátory
- Neobvyklá žádost uživatele o ticket pro službu, kterou dříve nevyužíval.
- Mnoho žádostí o tikety (EventID 4769) různých služeb z jednoho účtu v krátkém čase.
    - Běžní uživatelé žádají o jednotky (2 až 5) tiketů za minutu, zatímco automatizované nástroje o desítky až stovky tiketů za sekundu.
- Detekce nástrojů a Powershell skriptů pro Kerberoasting a offline password/hash cracking. 

## Reakce

### 0. Kontrola false positive
Ideálně by všechny účty měly používat šifrování pomocí AES (Advanced Encryption Standard).
Služby, které nepoužívají AES:
- **TODO: Doplnit výjimky, pokud existují.**

Při mnoha žádostech o tiket v krátkém časovém okně ověřit s majitelem účtu, zda se jednalo o legitimní aktivitu (např. service discovery, administrátorský zásah).

### 1. Zjištění stavu
1. Kontrola účtů, na které byl Kerberoasting cílen, na podezřelou aktivitu PO Kerberoastingu = PO vyžádání tiketů s hashem těchto služeb. Např.:
    - Přihlášení: Event ID 4624 (successful logon), Account Name je roven SamAccountName servisního účtu , type 2 (interactive) nebo 3 (network) mimo obvyklé servery.
    - Opakované neúspěšné přihlášení: Event ID 4625 (failed logon), opakované přihlášení z různých stanic v krátkém časovém okně. <= automatické nástroje na lateral movement
    - Explicitní použití hesla v RunAs: Event ID 4648 (explicit credential logon) na neobvyklé stanici. <= manuální použití v RunAs nebo podobném
    - Sysmon event - použití hesla v terminálu: Event ID 1 (process creation event).
2. Eskalace, došlo-li ke kompromitaci administrátorského účtu.

### 2. Izolace
Ve spolupráci s příslušnými administrátory:
1. Izolace stanice, ze které běžel DCSync.
    - Nastavení firewall pravidel pro úplnou izolaci napadeného stroje - přerušení veškerých spojení.
2. Deaktivace účtu spouštějícího Kerberoasting.
    - **TODO ME kde najdu uživatelovo ID**
3. Dle potřeby deaktivace servisních účtů, u kterých bylo prolomeno heslo - byla u nich pozorována neobvyklá aktivita po detekovaném Kerberoastingu.

### 3. Změna přihlašovacích údajů
Ve spolupráci s příslušnými administrátory:
1. Změna hesel kompromitovaných služeb v pořadí dle jejich významnosti.
2. Změna hesel všech služeb, které byly terčem útoku.
3. Změna hesla kompromitovaného účtu.

### 4. Zjištění rozsahu útoku
1. Prozkoumání napadeného stroje na použití nástrojů *Rubeus*, *Impacket*, *GetUserSPNs* nebo jiné PowerShell skripty na Kerberoasting.
2. Zjištění, jak se útočníkovi povedlo kompromitovat účet - phishing, brute force, malware/infostealer, ...
    - Existují další upozornění na aktivitu uživatele (např. od antiviru)?
    - Jaké aplikace uživatel spouštěl?
    - S jakými stroji a službami uživatel komunikoval?
    - Jaká přenosná zařízení připojil k počítači?
    - Jaké navštěvoval stránky a jaké soubory stahoval?
3. Audit přidělených SPN a souvisejících změn.
4. Audit změn ACL (Access Control List) pravidel.
5. Kontrola persistence - nové účty, scheduled tasks, lateral movement
