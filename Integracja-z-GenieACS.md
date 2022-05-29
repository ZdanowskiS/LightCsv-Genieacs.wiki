## Klasy
1. LCsvGenieacs - zawiera działania specyficzne dla sposobu przechowywania danych w LightCSV. Możliwe jest zastąpienie działń na plikach przez wprowadzanie danych do bazy danych, bez zmiany kolejnych elementów

2. LCsvCache - tworzy cache odpowiedzi GenieACS w formie plików JSON.

3. LCsvGenieacsApi - pozwala na komunikację z GenieACS. Może wykorzystywać cache jeżeli przekazany zostanie odpowiedni obiekt.

4. LCPE - łączy deviceid z parametrami do wykonania konkretnej czynności.

5. BaseCPE - zawiera jedynie wybrane elementy modelu TR-098. Z założenia elementy obsługiwane przez CPE nieznajdujące się w standardzie mogą być wpisane w pliki CSV. Ewentualnie w formie kolejnych klas dziedziczących podstawową funkcjonalność.

Do komunikacji z GenieACS potrzebna jest jedynie klasa LCsvGenieacsApi. Pozostałe elementy można zmienić stosownie do potrzeb systemu z którym ma ona współpracować.