# Peruskäyttöjärjestelmän asennus
Käyttöjärjestelmänä on Debian 10.2. Asennus tehdtiin suomeksi, jolloin saatiin maa-asetukset tietokantakäyttöön sopiviksi.

| Asetus | Arvo |
|---|---|
| Host name | postgres |
| Network | firma.intra |
| Super User | root |
| Super User password | Q2werty |
| User Full Name | Mika Vainio |
| User Name | mikav |
| User password | Q2werty |
| Desktop Environment | Gnome |

## VMWare Tools
VMWare Tools -asennus ei onnistu 10.2 versioon puuttuvien kirjastojen takia. Tästä syystä asennettiin Open VM Tools.

```
apt-get update
apt-get install open-vm-tools
```
# EDB PostgreSQL


