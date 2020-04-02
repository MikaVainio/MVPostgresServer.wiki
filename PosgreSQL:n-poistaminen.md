# Tietokantapalvelimen asennuksen poisto
Debianissa ja siihen perustuvissa Linux-jakeluissa, kuten Ubuntussa tietokannan asennus voidaan poistaa käyttämällä pakettien hallintaa ja poistamalla asennuspaketit sekä palvelimen käyttämät hakemistot.

## APT-komennot
Pääkäyttötilassa suoritetaan seuraavat komennot
```
apt-get --purge remove postgresql
apt-get purge postgresql*
apt-get --purge remove postgresql postgresql-doc postgresql-common
```
## Asennuspakettien poistaminen
Selvitetään, mitä PostgreSQL-asennuspaketteja järjestelmästä löytyy
```
dpkg -l | grep postgres
```
Poistetaan asennuspaketit `apt-get --purge remove`komennolla, jonka perään annetaan asennuspaketin nimi tai nimet välilyönnillä erotettuna.

## Hakemistojen poistaminen
Poistetaan asennuksesta syntyneet hakemistot. Hakemistojen alihakemistot poistetaan samalla
```
rm -rf /var/lib/postgresql/
rm -rf /var/log/postgresql/
rm -rf /etc/postgresql/
```