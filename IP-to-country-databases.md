## [DB-IP](https://db-ip.com/)

Data source: `WebNet77IPv4CSVFileSource`
* http://software77.net/geo-ip/?DL=1

Data source: `WebNet77IPv6CSVFileSource`
* http://software77.net/geo-ip/?DL=7

Example:

```c#
var resolver = new IP2CountryResolver(
    new DbIpCSVFileSource(@"D:\files\dbip-country-2018-02.csv.gz")
);
```

## [IP2IQ](http://www.ip2iq.com/)

Data source: `IP2IQCSVFileSource`
* http://www.ip2iq.com/get?ip2-cc.csv.gz

Example:

```c#
var resolver = new IP2CountryResolver(
    new IP2IQCSVFileSource(@"D:\files\ip2-cc.csv.gz")
);
```

## [IP2Location.Lite](https://lite.ip2location.com/)

Data source: `IP2LocationFileSource`
* https://lite.ip2location.com/download?db=db1&type=csv&version=4
* https://lite.ip2location.com/download?db=db3&type=csv&version=4
* https://lite.ip2location.com/download?db=db5&type=csv&version=4
* https://lite.ip2location.com/download?db=db9&type=csv&version=4
* https://lite.ip2location.com/download?db=db11&type=csv&version=4
* https://lite.ip2location.com/download?db=db1&type=csv&version=6
* https://lite.ip2location.com/download?db=db3&type=csv&version=6
* https://lite.ip2location.com/download?db=db5&type=csv&version=6
* https://lite.ip2location.com/download?db=db9&type=csv&version=6
* https://lite.ip2location.com/download?db=db11&type=csv&version=6

See [IP2Location LITE Support](https://github.com/RobThree/IP2Country/issues/1#issuecomment-470929273) for more information. You'll need an account to download these files.

Example:

```c#
var resolver = new IP2CountryResolver(
    new IP2LocationFileSource(@"D:\files\IP2LOCATION-LITE-DB11.CSV")
);
```

## [Ludost](https://ip.ludost.net/)

Data source: `LudostCSVFileSource`
* https://ip.ludost.net/raw/country.db.gz

Example:

```c#
var resolver = new IP2CountryResolver(
    new LudostCSVFileSource(@"D:\files\country.db.gz")
);
```

## [IPToASN](https://iptoasn.com/)

Data source: `IpToAsnCSVFileSource`
* https://iptoasn.com/data/ip2country-v4.tsv.gz
* https://iptoasn.com/data/ip2country-v6.tsv.gz

```c#
var resolver = new IP2CountryResolver(new IIP2CountryDataSource[] {
    new IpToAsnCSVFileSource(@"D:\files\ip2country-v4.tsv.gz"),
    new IpToAsnCSVFileSource(@"D:\files\ip2country-v6.tsv.gz")
});
```

## [Markus Go's ip-countryside](https://github.com/Markus-Go/ip-countryside/)

Data source: `MarkusGoCSVFileSource`
* https://github.com/Markus-Go/ip-countryside/blob/downloads/ip2country.zip?raw=true

Example:

```c#
var resolver = new IP2CountryResolver(
    new MarkusGoCSVFileSource(@"D:\files\ip2country.zip")
);
```

## [MaxMind](https://www.maxmind.com/)

Data source: `MaxMindGeoLiteIPFileSource`
* https://geolite.maxmind.com/download/geoip/database/GeoLite2-City-CSV.zip
* https://geolite.maxmind.com/download/geoip/database/GeoLite2-Country-CSV.zip
* https://geolite.maxmind.com/download/geoip/database/GeoLite2-ASN-CSV.zip

Example:

```c#
var resolver = new IP2CountryResolver(
    // City level file
    new MaxMindGeoLiteFileSource(@"D:\files\GeoLite2-City-CSV_20190305.zip")
);
// OR:
var resolver = new IP2CountryResolver(
    // Country level file
    new MaxMindGeoLiteFileSource(@"D:\files\GeoLite2-Country-CSV_20190305.zip")
);
// OR:
var resolver = new IP2CountryResolver(
    // ASN file (doesn't contain country info)
    new MaxMindGeoLiteFileSource(@"D:\files\GeoLite2-ASN-CSV_20190305.zip")
);
```

Note that the constructor allows you to specify your preferred language (as long as it's included in the files obviously) and wether you want to read only IPv4 or IPv6 data or both.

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
    new RegistryCSVFileSource(@"D:\files\delegated-ripencc-extended-latest"),
    new RegistryCSVFileSource(@"D:\files\delegated-apnic-extended-latest"),
    new RegistryCSVFileSource(@"D:\files\delegated-arin-extended-latest"),
    new RegistryCSVFileSource(@"D:\files\delegated-lacnic-extended-latest"),
    new RegistryCSVFileSource(@"D:\files\delegated-afrinic-extended-latest")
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
    new WebNet77IPv4CSVFileSource(@"D:\files\IpToCountry.csv.gz"),
    new WebNet77IPv6CSVFileSource(@"D:\files\IpToCountry.6R.csv.gz")
});
```