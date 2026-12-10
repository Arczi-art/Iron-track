# IRON TRACK — wersja startowa

To jest działający prototyp PWA do osobistego planowania treningów.

## Co działa
- biblioteka 71 ćwiczeń z kategoriami, sprzętem, poziomem, opisem techniki i parametrami startowymi;
- wyszukiwarka i filtry;
- karty ćwiczeń i ulubione;
- kreator własnych planów;
- rejestrowanie ciężaru, powtórzeń i wykonanych serii;
- historia treningów;
- pomiary wagi i talii;
- eksport/import kopii danych;
- lokalne przechowywanie danych i podstawowa obsługa offline po pierwszym uruchomieniu.

## Instalacja na Androidzie
Aby zainstalować jako PWA, pliki muszą być opublikowane pod adresem HTTPS.
Najprostsza ścieżka:
1. Zaloguj się do GitHub i utwórz publiczne repozytorium `iron-track`.
2. Wgraj wszystkie pliki z tego folderu do głównego katalogu repozytorium.
3. W repozytorium wybierz Settings → Pages.
4. W sekcji Build and deployment ustaw Deploy from a branch, wybierz `main` i `/ (root)`, następnie Save.
5. Po opublikowaniu otwórz podany adres `https://...github.io/iron-track/` w Chrome na telefonie.
6. W Chrome wybierz menu ⋮ → Dodaj do ekranu głównego / Zainstaluj aplikację.

## Ważne ograniczenia wersji startowej
- Dane są przechowywane lokalnie w przeglądarce. Eksportuj kopię regularnie; nie ma jeszcze automatycznej synchronizacji w chmurze.
- Ilustracja na karcie ćwiczenia jest ikoną kategorii, a nie animacją poprawnej techniki. Bibliotekę animacji i zweryfikowanych filmów należy dodać jako osobny etap, aby nie pokazywać mylących demonstracji.
- Katalog zawiera 71 opisanych pozycji startowych. Rozbudowę do 700+ należy prowadzić przez dodawanie unikalnych, sprawdzonych wariantów, a nie automatyczne duplikowanie.
- Zalecane serie i powtórzenia są orientacyjne. Dostosuj je do poziomu, regeneracji i tolerancji ruchu. Przy bólu lub ograniczeniach zdrowotnych ćwiczenie wymaga indywidualnej oceny.

## Rozwój
Kod jest celowo prosty: `app.js` zawiera dane ćwiczeń i logikę aplikacji, `index.html` wygląd, `sw.js` cache offline.
