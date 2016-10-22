## O Gicie
Strona domowa: [git-scm](https://git-scm.com/)

**Git** - open source system kontroli wersji zaprojektowany do szybkiej i efektywnej pracy z małymi i wielkimi projektami z możliwie jak najprostszą obsługą za pomocą konsoli, lub zewnętrznych klientów GUI.

Firmy, które używają git'a: Google, Facebook, Microsoft, Twitter, LinkedIn, Netflix, Android, Linux, Rails...... przynajmniej 90% firm, deweloperów.

## Podstawy
### Przechowywanie danych
Git przechowuje dane w postaci migawek (snapshotów), czyli obraz całości projektu w danym momencie i przechowuję referencję. Prościej, jeżeli plik nie został zmieniony, to przekazujemy referencję (al'a link) do pliku z poprzedniej wersji. Dzięki takiemu sposobowi możemy przejść do dowolnego moment zapisanej historii.

![checkins over time](https://git-scm.com/figures/18333fig0105-tn.png)

### Operacje w git
Prawie wszystkie zmiany, zapisy wykonujemy lokalnie. Posiadamy cała historię na urządzeniu, na którym mamy repozytorium, a dzięki temu nie musimy mieć internetu, żeby pracować dalej i zatwierdzać zmiany. Jeden z momentów, gdzie musimy posiadać dostęp do sieci, to na przykład wysłanie danych na serwer i pobieranie ich z powrotem.