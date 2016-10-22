## Słowem wstępu
Wiedza przedstawiona w tym miejscu, to tylko pigułka wiedzy na start.

W celu nauki teorii zachęcam Cię do przeczytania lektury na temat git'a. Praktykować trzeba systematycznie i uczyć się na błędach.

Wiki pod kątem git'a będzie rozwijane cyklicznie.

## O Gicie
Strona domowa: [git-scm](https://git-scm.com/)

**Git** - open source system kontroli wersji zaprojektowany do szybkiej i efektywnej pracy z małymi i wielkimi projektami z możliwie jak najprostszą obsługą za pomocą konsoli lub zewnętrznych klientów GUI.

Firmy, które używają git'a: Google, Facebook, Microsoft, Twitter, LinkedIn, Netflix, Android, Linux, Rails...... przynajmniej 90% firm, deweloperów.

## Podstawy
### Przechowywanie danych
Git przechowuje dane w postaci migawek (snapshotów), czyli obraz całości projektu w danym momencie i przechowuję referencję. Prościej, jeżeli plik nie został zmieniony, to przekazujemy referencję (al'a link) do pliku z poprzedniej wersji. Dzięki takiemu sposobowi możemy przejść do dowolnego moment zapisanej historii.

![checkins over time](https://git-scm.com/figures/18333fig0105-tn.png)

### Operacje w git
Prawie wszystkie zmiany, zapisy wykonujemy lokalnie. Posiadamy cała historię na urządzeniu, na którym mamy repozytorium, a dzięki temu nie musimy mieć internetu, żeby pracować dalej i zatwierdzać zmiany. Jeden z momentów, gdzie musimy posiadać dostęp do sieci, to na przykład wysłanie danych na serwer i pobieranie ich z powrotem.

### Modyfikowanie historii
Git wyłącznie dodaje nowe dane do bazy danych (można różnymi sposobami próbować wycofać/skasować zmiany w historii, ale jest to trudne i może prowadzić do uszkodzenia repozytorium).

### **Stany plików** (Ważne)
Pliki mogą znajdować się w trzech stanach (zatwierdzony, zmodyfikowany, śledzony)

90% sytuacji jak pracujemy z gitem:

1. Modyfikujemy plik w katalogu roboczym.

2. Oznaczamy zmodyfikowane pliki jako śledzone (dodajemy bieżący stan jako migawkę)

3. Zatwierdzamy przez operację commit. Zawartość plików z przechowalni zapisana zostaję jako migawka projektu w repozytorium.

### Instalacja git na różnych systemach
[Dokumentacja](https://git-scm.com/book/pl/v1/Pierwsze-kroki-Instalacja-Git)

### Konfiguracja
W konsoli lub bash:

Komendy
```bash
git config --global user.name "My name"
git config --global user.email "my@email.com"
git config --global color.ui true // kolorowanie składni w konsoli
```

Trzy poziomy ustawień
```
system - dla wszystkich użytkowników komputera
global - dla obecnie zalogowanego
local - dla konkretnego repozytorium
```

[Dokumentacja](https://git-scm.com/book/pl/v1/Pierwsze-kroki-Wst%C4%99pna-konfiguracja-Git)

## Dla osób używających konsoli (polecamy)
[git-scm](https://git-scm.com/book/pl/v1/Podstawy-Gita-Pierwsze-repozytorium-Gita)

## Popularne platformy dla git
* [Github](https://github.com/)
* [Bitbucket](https://bitbucket.org/)
* [Gitlab - rozwiązanie dla własnego hostingu](https://about.gitlab.com/)

## Github
* Rejestrujemy się na [Github](https://github.com/)
* Tworzymy swoje repozytorium

```
Repository name - nazwa, pod jaką będzie nasze repozytorium kodu
Description - opis, który zobaczą osoby, które odwiedzą repozytorium (opcjonalnie)
Type - Public/Private (dużo zalet ma publiczne repozytorium, darmowe narzędzia, pomoc zainteresowanych osób, współdzielenie się wiedzą.
Initialize this repository with a README - pozwala zainicjalizować repozytorium, aby było gotowe do pracy po ściągnięciu na komputer.
.gitignore - jeżeli pracujemy z wykorzystaniem środowisk, które tworzą tymczasowe pliki, to należy wykluczyć je ze śledzenia, ponieważ w przeciwnym wypadku wylądują na serwerze.
License - typ licencji (polecam poczytać o MIT)
```

### Krótko o centrum repozytorium
```
Watchers - osoby, które śledzą i otrzymują notyfikację o zmianie w repozytorium
Stars - odpowiednik lajków
Fork - osoby, które sklonowały repozytorium i rozwijają je w ramach swojego repozytorium
Code - przegląd wszystkiego, co związane plikami i nie tylko
Issues - problemy zgłoszone przez osoby (np. złe działa kod)
Pull request - zmiany osób z zewnątrz repozytorium, które chcą dodać swój kod do naszego repozytorium
Projects - repozytorium możemy dzielić na projekty
Wiki - możemy opisywać nasze repozytorium w postaci wiki al'a Wikipedia
Pulse - statystyki aktualne z bieżącego okresu
Graphs - statystyki ogólne
Settings - ustawienia naszego repozytorium
```

### Zakładka code
```
Description - opis repozytorium
Commit - ilość migawek z historią kto i kiedy zatwierdził i wrzucił zmiany
Branch - gałąź, praca na wielu wersjach repozytorium
Releases - wersje oznaczone jako finalne
Contributor - ilość osób pracujących z tym repozytorium
License/MIT - typ licencji

Branch - aktualna galąź na której pracujemy
New pull request - "prośba" o dodanie kodu
Create new file - dodanie nowego pliku z poziomu github
Upload files j.w.
Find file - wyszukiwanie pliku, który nas interesuje z tego repozytorium
Clone or download - ścieżka do naszego repozytorium, która pozwoli nam pobrać na dysk lokalny aktualną wersję.
```

### Pojęcia
* Commit - zatwierdzanie zmian

* Pull - pobieranie zmian z serwera

* Push - wysłanie zmian na serwer

* Origin - serwer

* Branch - aktualna galąź, na której pracujemy

* Git flow - jak pracujemy z gałęziami -> [Cheatsheet](http://danielkummer.github.io/git-flow-cheatsheet/)

* Checkout - przenoszenie się pomiędzy gałęziami i historią

* Master - gałąź tzw. produkcyjna, gdzie znajduję sie aktualna wersja naszej aplikacji.

* Develop - gałąź tzw. rozwojowa, pracujemy na niej ciąglę

* Feature branch - gałąź wychodząca z develop'a, kiedy pracujemy nad jakąś większa funkcjonalnościa

* Marge - scalanie gałęzi do w której znajdujemy się aktualnie 

* Rebase - scalenie gałęzi do pionu (z usunięciem gałęzi)

* Conflict - występuje wtedy, gdy współpracujemy nad jednym plikiem i ktoś wcześniej zmienił dane miejsce

* Resolving conflict - rozwiązywanie konfliktu -> narzędzie KDiff3 (pomocne GUI)

* .gitignore - miejsce gdzie określamy, które pliki / foldery mają zostać pomijane przy śledzeniu i wysyłaniu zmian na serwer.

* Fork - clone innego repozytorium

* Pull request - wysłanie zmian do repozytorium z "prośbą" o rozpatrzenie i dodanie.

### Praktyka z użyciem GUI (Sorcetree)
* [Klient Sourcetree](https://www.sourcetreeapp.com/)

* [Youtube w języku angielskim](https://www.youtube.com/watch?v=UD7PV8auGLg)

* [Alternatywne programy np. na linux'a](https://git-scm.com/download/gui/linux)

## Źródła
[git-scm](https://git-scm.com/book/pl/v1/Pierwsze-kroki-Podstawy-Git)

[atlassian](https://www.atlassian.com/git/tutorials/)
