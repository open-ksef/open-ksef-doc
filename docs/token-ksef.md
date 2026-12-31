---
title: Token KSeF
---

# Token KSeF

OpenKSeF łączy się z KSeF tokenem KSeF albo [certyfikatem KSeF](certyfikat-ksef). Token generuje podatnik w narzędziu Ministerstwa Finansów, a potem wkleja go w OpenKSeF. Bez tokenu lub certyfikatu firma nie pobiera ani nie wystawia faktur.

Token zostaje domyślnym sposobem logowania. Od v0.0.13 możesz zamiast tokenu wgrać certyfikat KSeF: [Certyfikat KSeF](certyfikat-ksef). Firmy z certyfikatem z wcześniejszych wersji: [Firma z certyfikatem](#firma-z-certyfikatem).

## Wygeneruj token

1. Otwórz Aplikację Podatnika KSeF 2.0 w tym samym środowisku, w którym działa Twoja instancja ([Środowiska KSeF](instalacja/konfiguracja#środowiska-ksef)):
   - produkcja: [ap.ksef.mf.gov.pl](https://ap.ksef.mf.gov.pl),
   - test: [ap-test.ksef.mf.gov.pl](https://ap-test.ksef.mf.gov.pl).
2. Zaloguj się pieczęcią kwalifikowaną firmy albo jako osoba z uprawnieniami do firmy w KSeF: podpisem kwalifikowanym lub Profilem Zaufanym. To logowanie jest potrzebne tylko do wygenerowania tokenu. OpenKSeF go nie wykonuje.
3. Wygeneruj token z dwoma uprawnieniami:
   - **Przeglądanie faktur** (w API KSeF `InvoiceRead`), aby pobierać faktury,
   - **Wystawianie faktur** (`InvoiceWrite`), aby je wysyłać.
4. Skopiuj token od razu. Aplikacja Podatnika pokazuje go tylko raz.

Uprawnień tokenu nie da się zmienić. Jeśli brakuje uprawnienia, wygeneruj nowy token i podmień go w OpenKSeF.

Bez uprawnienia **Wystawianie faktur** tylko odbierasz faktury, bez ich [wystawiania](wystawianie-faktur#token-ksef).

Do przejęcia firmy dodanej przez kogoś innego potrzebny jest osobny token z uprawnieniem **Zarządzanie uprawnieniami**: [Przejęcie firmy tokenem KSeF](wspolne-firmy#przejęcie-firmy-tokenem-ksef).

## Wklej token w OpenKSeF

- **Portal, nowa firma:** krok **Połącz z KSeF** w pierwszej konfiguracji.
- **Portal, istniejąca firma:** **Firma** > **Dostęp do KSeF i pobieranie**, przycisk **Dodaj token** albo **Zapisz token**. Nowy token zastępuje poprzedni.
- **Aplikacja mobilna:** krok z tokenem w pierwszej konfiguracji firmy. Token zmienisz później w portalu.

Token zapisuje, zmienia i usuwa tylko właściciel lub administrator firmy. Pozostałe role widzą typ i datę aktualizacji: [Role](wspolne-firmy#role).

Firma ma jeden token, wspólny dla wszystkich osób z dostępem. OpenKSeF przechowuje go zaszyfrowany i nie pokazuje go ponownie: portal wyświetla tylko datę ostatniej aktualizacji.

Po zapisaniu uruchom **Pobierz z KSeF**, aby sprawdzić, czy token działa.

## Firma z certyfikatem

Certyfikat KSeF działa zamiast tokenu przy pobieraniu i wysyłce faktur. Certyfikatu zapisanego w v0.0.12 lub starszej nie da się odczytać: pobieranie i wysyłka nie działają, dopóki nie wgrasz go ponownie albo nie zastąpisz tokenem w **Firma** > **Dostęp do KSeF i pobieranie**: [Certyfikat z wcześniejszych wersji](certyfikat-ksef#certyfikat-z-wcześniejszych-wersji). Nowy token zastępuje certyfikat.

## Ważność

Logowanie tokenem działa także po 2026 roku ([Dz.U. 2026 poz. 1771](https://api.sejm.gov.pl/eli/acts/DU/2026/1771/text.pdf)). Każdy token ma jednak termin ważności:

- token wygenerowany przed 1 stycznia 2027 r.: do 30 listopada 2027 r.,
- nowy token wygenerowany od 1 stycznia 2027 r.: najwyżej 365 dni, a gdy nie podano okresu, 90 dni.

Token nie odnawia się sam. Przed końcem ważności wygeneruj nowy i podmień go w OpenKSeF. Tokeny testowe: [Ważność tokenu na KSeF TEST](instalacja/wyprobuj-na-ksef-test#ważność-tokenu-na-ksef-test). Zamiast tokenu możesz użyć [certyfikatu KSeF](certyfikat-ksef#ważność-i-odnowienie).

Token przestaje działać także wtedy, gdy unieważnisz go w Aplikacji Podatnika. Wtedy wygeneruj nowy i podmień go w OpenKSeF.

## Źródła

- [Aplikacja Podatnika KSeF 2.0](https://ksef.podatki.gov.pl/aplikacja-podatnika-ksef-20/) i [wersja testowa](https://ksef.podatki.gov.pl/aplikacja-podatnika-ksef-20/aplikacja-podatnika-ksef-20-wersja-testowa/) (Ministerstwo Finansów)
- [Zarządzanie tokenami KSeF](https://github.com/CIRFMF/ksef-api/blob/main/tokeny-ksef.md) (dokumentacja API KSeF 2.0)
- [Środowiska KSeF API 2.0](https://github.com/CIRFMF/ksef-api/blob/main/srodowiska.md)
- [Uwierzytelnianie](https://github.com/CIRFMF/ksef-api/blob/main/uwierzytelnianie.md) (dokumentacja API KSeF 2.0)
