# Palvelimen hallintatyökalu
Koneeseen asennettiin Webmin-pääkäyttötyökalu.

## APT-asennus
Asennusohje löytyy [täältä](http://www.webmin.com/deb.html)

Webmin pakettien määrittely `sources.list`-tiedostoon:

```
deb https://download.webmin.com/download/repository sarge contrib
```

Ohjelmisto kuuntelee TCP-porttia 10000. Liikenne tapahtuu HTTPS-protokollalla.