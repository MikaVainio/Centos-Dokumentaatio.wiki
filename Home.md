# Virtuaalikone
Järjestelmä asennettin VMWare-virtuaalikoneeseen. Virtuaalikoneen asetukset ovat seuraavat:

| Asetus | Arvo 
|---|---|
Nimi | CentOS 8
Hakemisto | `D:\Ma-Ti\Centos8`
VMWare versio | 16
Prossessoreita / ytimiä | 1
RAM | 1 GB
Levytila | 20 GB
Verkkokortti | NAT
Kytketyt laitteet | USB-ohjain, äänikortti, tulostin, näyttö
Asennusmedia | `I:\lnx\CentOS\CentOS-8.3.2011-x86_64-dvd1.iso` (I:-asema `\\10.30.66.20\image`)

# Centos-käyttöjärjestelmä
Virtuaalikoneeseen asennettiin CentOS 8 seuraavin asetuksin:

| Asetus | Arvo 
|---|---|
Maa-asetus | Suomi
Näppäimistö | suomalainen
Pääkäyttötunnus | Root, salasana Q2werty
Aikavyöhyvke | Helsinki ( GMT + 2 h)
Verkkokortti | Ethernet (ens33), DHCP käytössä
Ensimmäinen käyttäjä | mikav, salasana Q2werty

Muut asetukset käyttöjärjestelmän oletuksin.

## Kielen muutos
Käyttöjärjestelmän näyttökieleksi on muutettu englanti (US), näppäimistö ja esitystapa jätettiin suomen kieliseksi. 

![Kielen vaihtaminen asetuksista](https://github.com/MikaVainio/Centos-Dokumentaatio/blob/main/Screenshot%20from%202021-02-02%2013-58-36.png)

## Virtuaaliset laiteohjaimet
Laiteohjaimet asennettiin virtuaalikoneeseen Open VMTools:n avulla Asennusohjeet löytyvät [VMWaren ohjesivustosta](https://docs.vmware.com/en/VMware-Tools/11.2.0/com.vmware.vsphere.vmwaretools.doc/GUID-C48E1F14-240D-4DD1-8D4C-25B6EBE4BB0F.html).

Open VM Tools asennetaan graafisella käyttöliittymällä varustettuun koneeseen seuraavasti:

```shell
sudo yum install open-vm-tools-desktop
```
Open VMTools asennetaan oletuksena käyttöjärjestelmän aennuksen yhteydessä. Komennon suorittaminen mahdollistaa asennuksen tarkistamisen ja tarvittaessa päivittämisen.

## Sovellusten asennukset
### Microsoft Teams
Sovellus asennettiin terminaalista pääkäyttäjänä `su`-komennolla:

```shell
cd /tmp
wget https://packages.microsoft.com/yumrepos/ms-teams/teams-1.3.00.5153-1.x86_64.rpm
dnf install teams-1.3.00.5153-1.x86_64.rpm
```

### Libre Office
Koneeseen asennettiin Libre Office -paketista seuraavt ohjelmat:
1. Write-tekstinkäsittely
2. Calc-taulukkolaskenta
3. Impress-esitysgrafiikka

## Verkkoasetukset
Koneessa on yksi Ethernet-verkkokortti VMWaren NAT-vekkoon kytkettynä

| Asetus | Arvo |
|---|---|
MAC-osoite | 00:0C:29:8D:6D:72
IP-osoite | 192.168.196.140 (DHCP)
Reititin (oletus yhdyskäytävä) | 192.168.196.2
DNS-palvelin | 192.168.196.2