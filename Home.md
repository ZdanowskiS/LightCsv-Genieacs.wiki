Welcome to the LightCsv-Genieacs wiki!

LightCsv-GenieACS pozwala przechowywać parametry konfiguracji CPE oraz w ograniczonym zakresie kontrolować urządzenia.
Pełna funkcjonalność wymaga instalacja SMART-ów.

Głównym celem LightCSV jest pokazanie działającego przykładu integracji GenieACS. Tym samym ułatwiając integrację dowolnego istniejącego rozwiązania z GenieACS. Z tego też powodu LightCSV nieużywa żadnego frameworka. Poza Smartami dla wyglądu, cały kod jest niezależny od dodatkowych elementów w tym composera. Sprowadza to instalację do minimum kroków i upraszcza kod, eliminując zewnętrzne zależności.

Jednocześnie LightCSV może byś używany do produkcyjnej konfiguracji niektórych modelów urządzeń. Niepozwala na wykonanie konfiguracji w wielu etapach. Pozwala jednak konfigurować prostrze przypadki, zarządzać urządzeniami i testować funkcjonalności nowych modelów.

Zanim przydatny będzie LightCSV lub inne analogiczne rozwiazanie konieczne jest uruchomienie DHCP, Genieacs i zrozumienie jak skonfigurować posiadane urządzenia. LightCSV zamyka łańcych narzędzi potrzebnych do automatycznej konfiguracji CPE z wykorzystaniem protokołu TR-069.

# DHCP

 Nie każdy serwer dhcp obsługuje opcję 43.
Dostępny na Linuxie _isc-dhcp-server_  pozwala na konfigurację wybranych opcji. Wymagane parametry mogą się zmieniać zależnie od modelu. Dla wielu modelów możliwe jest definiowanie klas identyfikowanych po fragmencie adresu MAC.
```
option space tr069;
option tr069.acs-enable code 1 = text;
option tr069.acs-server-url code 2 = text;
option tr069.acs-login code 3 = text;
option tr069.acs-password code 4 = text;
option tr069.acs-periodicinforminterval code 5 = text; 
option dhcp-parameter-request-list = concat(option dhcp-parameter-request-list,2b);

subnet 192.2.1.0 netmask 255.255.255.0 {
	range 192.2.1.10 192.2.1.140;
	option routers 192.2.1.2;
	vendor-option-space tr069;
	option tr069.acs-login "login";
	option tr069.acs-password "pass123";
	option tr069.acs-server-url "http://192.2.1.2:7547/";
}
```

Zakładając że login i hasło pokrywają się z danymi w GenieACS. Powyższa konfiguracja powinna umożliwić komunikację dla modelów niewymagających dodania "acs-enable".

# GenieACS
[Instrukcja instalacji GenieACS](http://docs.genieacs.com/en/latest/installation-guide.html) dostępna jest na stronach projektu.

Skonfigurowanie urządzenia zależnie od potrzebnych opcji i zachowania danego modelu może wymagać podzielenia procesu na wiele kroków. W prostym wariancie zgłaszające się urządzenie z eventem _0 Bootstrap_ otrzymuje pełną konfigurację.
Preset uruchamia provisioning, który przekazuje parametry i dane. Informacje te mogą być wczytane z innego systemu jak LightCsv-Genieacs. Mogą również być wpisane w samym provisioningu. Jednak przy większej ilości CPE właściwie niemożliwe jest zarządzanie takim rozwiązaniem.

W bardziej złożonych sytuacjach, urządzenia są czasowo rozłączane w trakcie konfiguracji. Wówczas dalsza część konfiguracji musi odbyć się po ponownym zgłoszeniu urządzenia.
W takiej sytuacji LightCsv w bieżącej formie przestaje być wystarczający. Nie uwzględnia on bowiem kontynuowania konfiguracji rozbitej na etapy.

# Urządzenia kompatybilne z TR-069

Szukając urządzeń kompatybilnych z tym rozwiazaniem, można kontaktować się z: ziemowitm@icloud.com.

Wsparcie we wdrożeniach: sylwesterzdanowski@gmail.com