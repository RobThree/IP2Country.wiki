## [DB-IP](https://db-ip.com/)

Data source: `WebNet77IPv4CSVFileSource`
* http://software77.net/geo-ip/?DL=1

Data source: `WebNet77IPv6CSVFileSource`
* http://software77.net/geo-ip/?DL=7

Example:

```c#
var resolver = new IP2CountryResolver(
    new DbIpCSVFileSource(@"D:\files\dbip-country-2018-02.csv.gz"))
);
```

## [IP2IQ](http://www.ip2iq.com/)

Data source: `IP2IQCSVFileSource`
* http://www.ip2iq.com/get?ip2-cc.csv.gz

Example:

```c#
var resolver = new IP2CountryResolver(
    new IP2IQCSVFileSource(@"D:\files\ip2-cc.csv.gz"))
);
```

## [Ludost](https://ip.ludost.net/)

Data source: `LudostCSVFileSource`
* https://ip.ludost.net/raw/country.db.gz

Example:

```c#
var resolver = new IP2CountryResolver(
    new LudostCSVFileSource(@"D:\files\country.db.gz"))
);
```

## [IPToASN](https://iptoasn.com/)

Data source: `IpToAsnCSVFileSource`
* https://iptoasn.com/data/ip2country-v4.tsv.gz (IPv4 data)
* https://iptoasn.com/data/ip2country-v6.tsv.gz (IPv6 data)

```c#
var resolver = new IP2CountryResolver(new IIP2CountryDataSource[] {
    new IpToAsnCSVFileSource(@"D:\files\ip2country-v4.tsv.gz")),
    new IpToAsnCSVFileSource(@"D:\files\ip2country-v6.tsv.gz"))
});
```

## [Markus Go's ip-countryside](https://github.com/Markus-Go/ip-countryside/)

Data source: `MarkusGoCSVFileSource`
* https://github.com/Markus-Go/ip-countryside/blob/downloads/ip2country.zip?raw=true

Example:

```c#
var resolver = new IP2CountryResolver(
    new MarkusGoCSVFileSource(@"D:\files\ip2country.zip"))
);
```

## [MaxMind](https://www.maxmind.com/)

Data source: `MaxMindGeoLiteIPCSVFileSource`
* http://geolite.maxmind.com/download/geoip/database/GeoIPCountryCSV.zip
* http://geolite.maxmind.com/download/geoip/database/GeoIPv6.csv.gz

Example:

```c#
var resolver = new IP2CountryResolver(new IIP2CountryDataSource[] {
    new MaxMindGeoLiteIPCSVFileSource(@"D:\files\GeoIPCountryCSV.zip")),
    new MaxMindGeoLiteIPCSVFileSource(@"D:\files\GeoIPv6.csv.gz"))
});
```

## Registries (RIPE, APNIC, ARIN, LACNIC and AFRINIC)

Data source: `RegistryCSVFileSource`
* http://ftp.ripe.net/ripe/stats/delegated-ripencc-extended-latest
* http://ftp.apnic.net/pub/stats/apnic/delegated-apnic-extended-latest
* http://ftp.arin.net/pub/stats/arin/delegated-arin-extended-latest
* http://ftp.lacnic.net/pub/stats/lacnic/delegated-lacnic-extended-latest
* http://ftp.afrinic.net/pub/stats/afrinic/delegated-afrinic-extended-latest

Example:

```c#
var resolver = new IP2CountryResolver(new IIP2CountryDataSource[] {
    new RegistryCSVFileSource(@"D:\files\delegated-ripencc-extended-latest")),
    new RegistryCSVFileSource(@"D:\files\delegated-apnic-extended-latest")),
    new RegistryCSVFileSource(@"D:\files\delegated-arin-extended-latest")),
    new RegistryCSVFileSource(@"D:\files\delegated-lacnic-extended-latest")),
    new RegistryCSVFileSource(@"D:\files\delegated-afrinic-extended-latest"))
});
```

## [WebNet77](https://webnet77.net/geo-ip/)

Data source: `WebNet77IPv4CSVFileSource`
* http://software77.net/geo-ip/?DL=1

Data source: `WebNet77IPv6CSVFileSource`
* http://software77.net/geo-ip/?DL=7

Example:

```c#
var resolver = new IP2CountryResolver(new IIP2CountryDataSource[] {
    new WebNet77IPv4CSVFileSource(@"D:\files\IpToCountry.csv.gz")),
    new WebNet77IPv6CSVFileSource(@"D:\files\IpToCountry.6R.csv.gz"))
});
```