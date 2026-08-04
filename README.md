# zabbix-sophos-xgs2100

Zabbix Template for Sophos XGS2100 (UTM)
Kompletan Zabbix šablon namenjen za praćenje resursa, interfejsa, sistemskih servisa i licenci na Sophos XGS2100 firewall uređajima.

Šta sve šablon prati?
Mrežni interfejsi i saobraćaj (Traffic):

Praćenje protoka po portovima (Port1, Port2, Port5, PortA1, PortA2, PortA3 i PortF1) sa automatskim proračunom saobraćaja u sekundi (CHANGE_PER_SECOND) i prikazom u odgovarajućim jedinicama (bps / Bps).

Sistemski resursi:

Iskorišćenje procesora (CPU Usage Percent) i temperatura procesora (CPU Temperature sa automatskim skaliranjem preko multiplikatora).

Iskorišćenje radne memorije (Memory Usage Percent) i diska (Disk Usage Percent).

Uptime uređaja i serijski broj.

Status o isteku licenci:

Praćenje statusa i datuma isteka za: Base Firewall, Network Protection, Web Protection i Mail Protection.

Sistemski servisi:

Nadzor rada ključnih servisa: AntiVirus (AV), DNS, HTTP Proxy, IPS, IPSec VPN, NTP, SSHd i SSL VPN.

Dashboard
U sklopu šablona dolazi definisan i vizuelno uređen dashboard "Network Information" sa prilagođenim SVG grafikonima i widget-ima za jasan uvid u stanje mrežnog saobraćaja i opterećenja sistema u realnom vremenu.

Instalacija i upotreba
Preuzmite fajl šablona sa ovog repozitorijuma (.yaml).

U vašem Zabbix interfejsu idite na Data collection -> Templates.

Kliknite na Import u gornjem desnom uglu, izaberite fajl i potvrdite uvoz.

Povežite uvezeni šablon XGS2100 na vaš Sophos host uređaj koji je podešen za SNMP praćenje.

Srećno,ako imate sugestije slobodno ih pišite.
