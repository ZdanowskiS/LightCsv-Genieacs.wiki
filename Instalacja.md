## Dodatkowe pakiety
Przed urchomieniem LightCsv konieczna jest instalacja curl.

Do automatycznej instalacji smartów potrzebna jest również klasa ZipArchive. 

LightCsv wymaga konfiguracji Apacha2 i włączenia RewriteEngine:
```
RewriteEngine On
RewriteCond %{HTTP:Authorization} ^(.*)
RewriteRule .* - [e=HTTP_AUTHORIZATION:%1]
FallbackResource /index.php
```

SMARTy mogą zostać zainstalowane ręcznie w katalogu LightCSV lub automatycznie. Instalacja automatyczna wymaga praw zapisu do katalogu.
Brak smartów znacząco ogranicza funkcjonalność LightCsv.
## Konfiguracja
```
[general]
ip =http://127.0.0.1:7557/
token= abcd1

cpedir = /var/www/LightCsv-Genieacs/cpe/

templatedir = /var/www/LightCsv-Genieacs/cpetemplate/

apinamelist = true

apiclasslist = true

downloadurl =http://192.168.1.1/download

[cache]
enable= false

refresh = 1000

dir = /var/www/LightCsv-Genieacs/cache/
```

### general
1. ip - adres pod którym dostępne jest API GenieACS
2. token - ciag znaków używany przez skrypty ext do komunikacji z LightCsv
3. cpedir - gdzie mają być przechowywane pliki csv z konfiguracjami CPE
4. templatedir - gdzie mają być przechwywane szablony konfiguracji, używane przy tworzeniu plików na bazie GenieACS i w cpeinfo
5. apinamelist/apiclasslist - czy dane maja być wczytywane z GenieACS, przy wyłączonym cache zwiększa obciążenie
6. downloadurl - gdzie znajduje sie plik używany do testu prędkości CPE

### cache
1. enable - true/false, 1/0 włączenie lokalnego przechowywania odpowiedzi z GenieACS
2. refresh - czas odświerzania lokalnej kopii danych
3. dir - gdzie maja być przechowywane dane

## Cache
Cache pozwala ograniczyć obciążenie GenieACS, jeżeli LightCSV jest zainstalowane na innym systemie.