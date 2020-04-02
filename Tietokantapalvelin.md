# Peruskäyttöjärjestelmän asennus
Käyttöjärjestelmänä on Debian 10.3. Asennus tehtiin suomeksi, jolloin saatiin maa-asetukset tietokantakäyttöön sopiviksi.

| Asetus | Arvo |
|---|---|
| Host name | postgres |
| Network | firma.intra |
| Super User | root |
| Super User password | Q2werty |
| User Full Name | Mika Vainio |
| User Name | mikav |
| User password | Q2werty |
| Desktop Environment | Gnome, KDE Plasma, Mate |

## VMWare Tools
VMWare Tools -asennus ei onnistu 10.3 versioon puuttuvien kirjastojen takia. Tästä syystä asennettiin Open VM Tools.

```
su
apt-get update
apt-get install open-vm-tools
```
## Sudoers-ryhmän päivitys
Oma käyttäjätunnus listättiin super user käyttäjiin
```
su -l
usermod -aG sudo mikav
```

# EDB PostgreSQL
Koneeseen asennettiin PostgreSQL versio 11 jakelun virallisesta repositoriosta.

```
su
apt-get update
apt-get install postgresql-11
```
## Asennus- ja asetushakemistot
Tietokantapalvelimen asennushakemisto on`/usr/share/postgresql/11/`

Asetusten hakemisto on `/etc/postgresql/11/main/`

Yhteydet paikalliseen lähiverkkoon on sallittu lisäämällä `pg_hba.conf`-tiedostoon seuraavat rivit:
```
# Allow local area network connections to all databases
host	all	all	192.168.196.0/24     md5
```
Palvelimen varsinainen verkkokortti otetaan käyttöön `postgresql.conf`-tiedostossa. Jakelun versiossa ainoastaan loopback-osoite on käytössä. Tiedostoon lisätään rivi, jolla palvelin saadaan kuuntelemaan kaikkia verkkokortteja.

```
listen_addresses = '*'
```
## Pääkäyttäjän määrittely
Asennus ei luo pääkäyttäjälle `postgres` salasanaa. Se määritellään seuraavasti:
```
su
su - postgres
psql -c "alter user postgres with password 'Q2werty'" 
ALTER ROLE
```
## PgAdmin 4 pääkäyttötyökalu
Pääkäyttötoimia varten koneeseen asennettiin PgAdmin 4 sekä Apache 2 web-palvelin.

Asennuksessa otetaan käyttöön erillinen repositorio ja siihen liittyvät salausavaimet:

```
su
apt-get install curl ca-certificates gnupg
curl https://www.postgresql.org/media/keys/ACCC4CF8.asc | apt-key add -
```
Lisäyksen jälkeen muokataan `pgdg.list`-tiedostoa komennolla:
```
nano /etc/apt/sources.list.d/pgdg.list
```
Tiedostoon lisätään rivi:
```
deb http://apt.postgresql.org/pub/repos/apt/ buster-pgdg main
```
Tiedosto tallennetaan ja suljetaan `nano`-editori. Web-aplvelimen ja pääkäyttötyökalun asennus käynnistetään komennoilla:
```
apt-get update
apt-get install pgadmin4  pgadmin4-apache2
```
## PostGIS-paikkatietolaajennus
Paikkatietokyselyjen ja funktioiden käyttö edellyttää PostGIS-laajennuksen asentamisen.

```
apt-get update
apt install postgis postgresql-11-postgis-2.5
```
PostgreSQL 12 tukee postGIS 3-versiota
```
pt-get update
apt install postgis postgresql-12-postgis-3
```