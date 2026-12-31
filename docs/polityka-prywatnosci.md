---
sidebar_position: 10
title: Polityka prywatności
---

# Polityka prywatności

*Ostatnia aktualizacja: 31 grudnia 2026 r.*

OpenKSeF to oprogramowanie z publicznie dostępnym kodem źródłowym do synchronizacji i przeglądania faktur z Krajowego Systemu e-Faktur (KSeF) oraz do wystawiania faktur. Ta polityka opisuje, jakie dane są przetwarzane w instancji OpenKSeF i jak są chronione.

---

## 1. Administrator danych

Administratorem danych osobowych jest właściciel instancji OpenKSeF, z której korzystasz. Każda wdrożona instancja ma swojego właściciela i działa niezależnie od innych.

Właściciel instancji podaje swoim użytkownikom swoją nazwę i dane kontaktowe. W portalu instancji znajdziesz je na stronie **Prywatność** pod adresem `/privacy`, np. `https://faktury.firma.pl/privacy` (link w stopce portalu). Jeśli ich nie znasz, zapytaj osobę, która dała Ci dostęp. Autorzy OpenKSeF nie mają dostępu do instancji, których sami nie prowadzą.

W sklepie Google Play aplikację OpenKSeF publikuje **Krystian Mikrut**. Wydawca aplikacji nie staje się przez to administratorem danych w instancjach, których nie prowadzi.

Jeśli jesteś nabywcą i Twoje dane znalazły się na fakturze wystawionej w OpenKSeF lub pobranej z KSeF, w sprawie tych danych skontaktuj się ze sprzedawcą.

---

## 2. Jakie dane zbieramy

### Dane konta użytkownika

- Adres e-mail (do logowania i powiadomień)
- Imię i nazwisko (opcjonalne przy rejestracji e-mailem; przy logowaniu przez Google pochodzą z konta Google)
- Identyfikator użytkownika w systemie Keycloak (OIDC)
- Kopia adresu e-mail, imienia i nazwiska oraz informacji, czy adres e-mail jest potwierdzony. Instancja zapisuje ją z danych logowania i odświeża przy korzystaniu z portalu i aplikacji, aby osoby z dostępem do tej samej firmy widziały Twoje imię i nazwisko zamiast identyfikatora
- Firmy, do których masz dostęp, Twoja rola w każdej z nich i ustawienie powiadomień o nowych fakturach dla każdej firmy

### Dane firmowe

- NIP (Numer Identyfikacji Podatkowej)
- Nazwa firmy (nazwa wyświetlana)
- Token autoryzacyjny KSeF lub certyfikat KSeF z kluczem prywatnym (zaszyfrowane)
- Adres e-mail do powiadomień o nowych fakturach (opcjonalny, ustawiany osobno dla każdej firmy; może należeć do innej osoby, np. księgowej)

### Dane faktur otrzymanych

- Dane faktur pobrane z KSeF: nagłówek (numer, kwoty, daty, dane kontrahentów, numer rachunku sprzedawcy) i pozycje faktury (nazwa towaru lub usługi, ilość, ceny, stawka VAT)
- Dane faktora (NIP, nazwa, numer rachunku), oznaczenia płatności z faktury (MPP, zapłata)
- Status płatności faktury, data jego ustawienia i identyfikator osoby, która go ustawiła
- Faktury są przechowywane w bazie danych instancji

### Dane faktur sprzedaży

- Dane faktur sprzedaży pobrane z KSeF, także wystawionych w innym programie: numer, kwoty, daty i dane nabywcy oraz pozycje faktury.

### Dane faktur wystawionych

- Dane sprzedawcy: NIP, nazwa, adres, numer rachunku
- Dane nabywcy. Firma: NIP, nazwa, adres. Osoba prywatna: imię i nazwisko lub nazwa oraz adres, bez NIP
- Nabywca zagraniczny: kraj, numer VAT UE lub numer podatkowy. Waluta i kurs. Rachunek zagraniczny sprzedawcy: IBAN, SWIFT, nazwa banku
- Numer faktury, daty, kwoty i pozycje faktury
- Po wysłaniu: plik XML, numer KSeF, UPO lub powód odrzucenia
- Od wersji 0.0.41 proformy: te same dane sprzedawcy, nabywcy, numer, daty, kwoty i pozycje. Proforma nie trafia do KSeF

### Szablony faktur

- Szablon zapisany przez użytkownika firmy: nazwa szablonu, dane nabywcy (jak wyżej, także osoby prywatnej), pozycje, metoda i termin płatności, waluta
- Lista **Ostatni nabywcy** i podpowiedzi pozycji nie są osobnym zbiorem danych. Powstają z faktur wystawionych i przyjętych w KSeF

### Remanenty

Od wersji 0.0.44, gdy użytkownik firmy utworzy remanent (spis z natury):

- Data spisu, okres zakupów, rodzaj cen (netto lub brutto), nazwa firmy na wydruku, daty utworzenia i zamknięcia
- Pozycje: nazwa towaru, jednostka, ilość, ceny, dostawca, a przy towarze obcym jego właściciel wpisany przez użytkownika
- Kopia danych z faktur zakupu użytych w remanencie: numer i data faktury, nazwa i NIP dostawcy, ilość, cena
- Remanent nie zapisuje, kto wpisał ilości. Zamknięcie, ponowne otwarcie i usunięcie trafia do historii zmian

### Historia zmian w firmie

- Kto (identyfikator, adres e-mail oraz imię i nazwisko z chwili zdarzenia), kiedy i co zrobił: oznaczenie faktury jako opłaconej lub nieopłaconej, zapisanie lub usunięcie tokenu albo certyfikatu KSeF, zaproszenie, ponowne wysłanie, odwołanie i przyjęcie zaproszenia, nadanie dostępu, zmiana roli, usunięcie z firmy lub jej opuszczenie, usunięcie adresu e-mail do powiadomień, przejęcie firmy tokenem KSeF (kody uprawnień tokenu i numer operacji uwierzytelnienia w KSeF, bez tokenu), od wersji 0.0.41 pobranie eksportu faktur (okres, rodzaje i liczba faktur), od wersji 0.0.44 zamknięcie, ponowne otwarcie i usunięcie remanentu (data spisu), wraz z osobą, której to dotyczy (identyfikator, adres e-mail albo oba)
- Reset weryfikacji dwuetapowej przez administratora instancji: kto go wykonał i czyje konto dotyczył (identyfikatory i adresy e-mail)
- Właściciel i Administrator firmy widzą historię w portalu (data, osoba, zdarzenie, szczegóły). Właściciel instancji może ją odczytać także z bazy danych

### Zaproszenia do firmy

- Adres e-mail osoby zaproszonej, wpisany przez zapraszającego, rola, kto zaprosił, kto przyjął zaproszenie, daty utworzenia, wygaśnięcia i przyjęcia
- Link z zaproszeniem jest ważny 14 dni i działa raz. Instancja przechowuje tylko skrót (hash) kodu z linku, nie sam link
- Jeśli instancja ma skonfigurowaną pocztę, zaproszona osoba dostaje e-mail z linkiem albo z informacją o nadanym dostępie

### Dane techniczne

- Token urządzenia (FCM/APNs) albo identyfikator urządzenia wygenerowany przez aplikację, gdy tokenu nie ma — do dostarczania powiadomień push
- Identyfikator instalacji Firebase, wersja aplikacji i identyfikator klienta (user agent) — zbiera je biblioteka Firebase w aplikacji na Androida. Od wersji 1.0.12 tylko po zgodzie na powiadomienia push
- Identyfikator i adres instancji — do rejestracji w usłudze relay push

---

## 3. Cel przetwarzania danych

| Dane | Cel | Podstawa prawna |
|------|-----|-----------------|
| E-mail, imię i nazwisko (jeśli podane), identyfikator OIDC | Uwierzytelnianie i obsługa konta | Umowa (art. 6 ust. 1 lit. b RODO) |
| NIP, nazwa firmy, token lub certyfikat KSeF | Synchronizacja faktur z KSeF | Umowa (art. 6 ust. 1 lit. b RODO) |
| Dane faktur, status płatności | Wyświetlanie i przeszukiwanie faktur, dane do przelewu | Umowa (art. 6 ust. 1 lit. b RODO) |
| Dane wystawionej faktury, w tym nabywcy będącego osobą prywatną | Wystawienie faktury i wysłanie jej do KSeF | Obowiązek prawny (art. 6 ust. 1 lit. c RODO, art. 106e ustawy o VAT) |
| Kopia wystawionej faktury w instancji | Podgląd faktury, pobieranie plików, wyjaśnienie numeracji | Prawnie uzasadniony interes sprzedawcy (art. 6 ust. 1 lit. f RODO) |
| Szablon faktury z danymi nabywcy | Szybsze wystawianie kolejnych faktur temu samemu nabywcy | Prawnie uzasadniony interes sprzedawcy (art. 6 ust. 1 lit. f RODO) |
| Remanent, w tym dane dostawców i właścicieli towarów obcych | Sporządzenie, wydruk i późniejsze sprawdzenie spisu z natury | Prawnie uzasadniony interes właściciela firmy (art. 6 ust. 1 lit. f RODO) |
| Token i identyfikator urządzenia; od wersji 1.0.12 na Androidzie także identyfikator instalacji Firebase, wersja aplikacji i identyfikator klienta | Dostarczanie powiadomień push | Zgoda (art. 6 ust. 1 lit. a RODO) |
| Identyfikator instalacji Firebase, wersja aplikacji, identyfikator klienta (Android, tylko wersje 1.0.11 i starsze) | Działanie biblioteki Firebase, przez którą przychodzą powiadomienia push | Prawnie uzasadniony interes wydawcy aplikacji (art. 6 ust. 1 lit. f RODO) |
| Adres e-mail do powiadomień (per firma) | Wysyłanie powiadomień e-mail o nowych fakturach | Umowa (art. 6 ust. 1 lit. b RODO) |
| Kopia e-maila, imienia i nazwiska, role i dostęp do firm | Pokazanie, kto ma dostęp do firmy i kto oznaczył fakturę jako opłaconą; kontrola uprawnień | Umowa (art. 6 ust. 1 lit. b RODO) |
| Historia zmian w firmie | Ustalenie, kto i kiedy zmienił status płatności, token KSeF lub dostęp do firmy, pobrał eksport faktur albo zamknął, otworzył lub usunął remanent, oraz bezpieczeństwo konta | Prawnie uzasadniony interes właściciela firmy i instancji (art. 6 ust. 1 lit. f RODO) |
| Zaproszenia do firmy | Nadanie dostępu do firmy osobie wskazanej przez zapraszającego; ochrona przed nadużyciem (limit zaproszeń) | Prawnie uzasadniony interes właściciela firmy (art. 6 ust. 1 lit. f RODO) |
| Logi techniczne serwera (identyfikator, e-mail, NIP, adres IP, adresy stron) | Działanie i bezpieczeństwo instancji, wykrywanie błędów i nadużyć | Prawnie uzasadniony interes właściciela instancji (art. 6 ust. 1 lit. f RODO) |
| Korespondencja w sprawie usunięcia konta | Realizacja prośby i wykazanie, że została zrealizowana | Obowiązek prawny (art. 6 ust. 1 lit. c w zw. z art. 12, art. 17 i art. 5 ust. 2 RODO) |

---

## 4. Powiadomienia push i usługa relay

Aplikacja mobilna OpenKSeF obsługuje powiadomienia push w modelu warstwowym:

1. **SignalR (lokalne)** — bezpośrednie połączenie WebSocket z Twoją instancją. Żadne dane nie opuszczają serwera.
2. **Relay OpenKSeF** — Twoja instancja wysyła powiadomienie do serwera relay (`push.open-ksef.pl`), który przekazuje je do urządzenia przez Firebase Cloud Messaging (Android) lub Apple Push Notification service (iOS). Relay przetwarza wyłącznie: identyfikator i adres instancji, token urządzenia i treść powiadomienia. Przy nowej fakturze treść to nazwa sprzedawcy, kwota i waluta faktury oraz identyfikatory firmy i faktury w OpenKSeF. Gdy nowych faktur jest więcej, podsumowanie zawiera nazwę firmy i liczbę nowych faktur. Gdy wystawiona faktura czeka na wyjaśnienie w KSeF, treść zawiera jej numer oraz identyfikatory firmy i faktury. Gdy ktoś nada Ci dostęp do firmy, treść zawiera nazwę i identyfikator tej firmy.
3. **Bezpośrednie FCM/APNs** — jeśli właściciel instancji skonfigurował własny projekt Firebase, powiadomienia są wysyłane bezpośrednio, bez udziału relay.

Relay `push.open-ksef.pl` prowadzą autorzy OpenKSeF. Administratorem danych w powiadomieniu jest właściciel instancji, z której ono pochodzi.

Od wersji 1.0.9 aplikacja rejestruje telefon na serwerze dopiero wtedy, gdy po zalogowaniu odpowiesz **Tak** na pytanie o powiadomienia. Bez tej zgody instancja nie wysyła na telefon push. Wybór jest zapamiętany osobno dla każdego konta na tym telefonie. Szczegóły: [Zgoda na powiadomienia w aplikacji](powiadomienia-push#zgoda-na-powiadomienia-w-aplikacji).

Od wersji 1.0.6 aplikacji push wyłączysz na ekranie **Konto** przełącznikiem **Powiadomienia push**. Aplikacja usuwa wtedy to urządzenie z serwera i instancja przestaje wysyłać na nie push. Od wersji 1.0.9 ustawienie dotyczy konta na tym telefonie. W wersjach 1.0.6–1.0.8 dotyczy telefonu: zostaje po wylogowaniu i obowiązuje każde konto zalogowane na tym telefonie. Szczegóły: [Wyłączanie powiadomień w aplikacji](powiadomienia-push#wyłączanie-powiadomień-w-aplikacji).

Od wersji 1.0.12 zgoda i przełącznik obejmują też bibliotekę Firebase w aplikacji na Androida. Biblioteka tworzy identyfikator instalacji Firebase i wysyła go do Google razem z wersją aplikacji i identyfikatorem klienta dopiero po odpowiedzi **Tak** albo po włączeniu przełącznika, razem z tokenem urządzenia. Gdy odpowiesz **Nie teraz**, wyłączysz przełącznik albo się wylogujesz, aplikacja wyłącza bibliotekę, usuwa urządzenie z serwera, a potem usuwa w Google token urządzenia i identyfikator instalacji. Jeśli w starszej wersji odpowiedziałeś **Nie teraz**, wersja 1.0.12 przy pierwszym uruchomieniu z dostępem do sieci usuwa w Google identyfikator instalacji utworzony przez starszą wersję.

W wersjach 1.0.11 i starszych zgoda i przełącznik nie obejmują biblioteki Firebase. Przy uruchomieniu aplikacji biblioteka tworzy identyfikator instalacji Firebase i wysyła go do Google razem z wersją aplikacji i identyfikatorem klienta, także zanim odpowiesz na pytanie o powiadomienia i gdy są wyłączone.

W wersjach do 1.0.5 przełącznik nie wyłącza powiadomień, a aplikacja rejestruje urządzenie po każdym zalogowaniu. Aby przestać je otrzymywać, zaktualizuj aplikację albo wybierz jeden ze sposobów:

- Wyloguj się z aplikacji i usuń urządzenie w portalu: **Telefon** > **Moje urządzenia**. Przy następnym logowaniu urządzenie zarejestruje się ponownie.
- Wyłącz powiadomienia dla aplikacji OpenKSeF w ustawieniach telefonu. Telefon przestanie je pokazywać, ale instancja może je nadal wysyłać.

---

## 5. Udostępnianie danych

- OpenKSeF **nie przekazuje** danych reklamodawcom ani firmom analitycznym.
- Dane mogą być przekazywane do:
  - **Ministerstwo Finansów, KSeF** — NIP i token lub certyfikat KSeF, w celu pobierania faktur, oraz wystawione faktury z danymi nabywcy, w celu wystawienia faktury w KSeF. Przy przejęciu firmy NIP i token KSeF podany przez przejmującego, w celu sprawdzenia prawa do przejęcia. Tego tokenu nie przechowujemy.
  - **Ministerstwo Finansów, wykaz podatników VAT (biała lista)** — NIP wpisany przy użyciu przycisku **Pobierz z NIP**.
  - **Firebase Cloud Messaging (Google)** — token urządzenia i treść powiadomienia (nazwa sprzedawcy, kwota, identyfikatory firmy i faktury, a przy wystawionej fakturze czekającej na wyjaśnienie w KSeF jej numer i identyfikatory; przy nadaniu dostępu nazwa i identyfikator firmy; gdy nowych faktur jest więcej, podsumowanie zawiera nazwę firmy i liczbę nowych faktur), w celu dostarczenia powiadomień push na Androida. Biblioteka Firebase w aplikacji przekazuje też Google identyfikator instalacji Firebase, wersję aplikacji i identyfikator klienta (user agent), od wersji 1.0.12 tylko po zgodzie na powiadomienia push.
  - **Apple Push Notification service (Apple)** — token urządzenia i treść powiadomienia, jak wyżej, w celu dostarczenia powiadomień push na iOS.
  - **Serwer SMTP wybrany przez właściciela instancji** — adres e-mail do powiadomień i treść powiadomienia o nowej fakturze (gdy nowych faktur jest więcej, podsumowanie zawiera nazwę firmy i liczbę nowych faktur), a przy zaproszeniu do firmy adres osoby zaproszonej, nazwę i NIP firmy, rolę, nazwę zapraszającego i link, a przy przejęciu firmy adres e-mail dotychczasowego Właściciela, nazwę i NIP firmy oraz imię i nazwisko lub adres e-mail nowego Właściciela, jeśli właściciel skonfigurował SMTP.
  - **Relay OpenKSeF** (`push.open-ksef.pl`) — jeśli włączona jest warstwa relay (domyślnie).
  - **Cloudflare** — ruch do relay `push.open-ksef.pl` i do niektórych instancji prowadzonych przez autorów OpenKSeF przechodzi przez sieć Cloudflare, która chroni go i przekazuje dalej. Cloudflare widzi adres IP nadawcy, adresy otwieranych stron i treść zapytań, w tym treść powiadomień wysyłanych do relay.
- Osoby z dostępem do tej samej firmy widzą, kto oznaczył fakturę jako opłaconą (imię i nazwisko lub adres e-mail). Właściciel i administrator firmy widzą też imiona i nazwiska, adresy e-mail i role osób z dostępem oraz adresy z oczekujących zaproszeń.

---

## 6. Przechowywanie danych

- Dane są przechowywane na serwerze właściciela instancji.
- OpenKSeF nie usuwa automatycznie danych firm ani faktur. Dane te zostają do czasu, gdy użytkownik usunie firmę albo właściciel instancji usunie je na żądanie lub z własnej decyzji.
- Firmę można usunąć razem z jej wystawionymi fakturami, chyba że ma fakturę w statusie **Wysyłanie** albo fakturę przyjętą na środowisku PRODUKCJA. O usunięcie danych takiej firmy poproś właściciela instancji.
- Faktura przyjęta na środowisku PRODUKCJA jest przechowywana w KSeF przez 10 lat, licząc od końca roku, w którym ją wystawiono ([art. 112aa ust. 1 ustawy o VAT, Dz.U. 2026 poz. 1263](https://api.sejm.gov.pl/eli/acts/DU/2026/1263/text.pdf)). Usunięcie firmy w OpenKSeF nie usuwa niczego z KSeF.
- Usunięcie firmy nie obejmuje kopii zapasowych właściciela instancji ani lokalnej kopii faktur w aplikacji mobilnej.
- Aplikacja mobilna przechowuje lokalną kopię faktur w bazie SQLite w prywatnym katalogu aplikacji na urządzeniu, bez dodatkowego szyfrowania.
- Tokeny i certyfikaty KSeF (z kluczem prywatnym) są szyfrowane w bazie danych (AES-256-GCM).
- Kopia e-maila, imienia i nazwiska jest przechowywana, dopóki nie usuniemy konta (sekcja 8). Dostęp do firmy znika po jej opuszczeniu, usunięciu z firmy albo usunięciu firmy.
- Szablony faktur są przechowywane, dopóki użytkownik firmy ich nie usunie albo dopóki istnieje firma. Usunięcie firmy usuwa jej szablony.
- Remanenty są przechowywane, dopóki użytkownik firmy ich nie usunie albo dopóki istnieje firma. OpenKSeF nie usuwa ich automatycznie. Usunięcie firmy usuwa jej remanenty, więc wcześniej zachowaj podpisane wydruki. Usunięcie faktury nie zmienia zamkniętego remanentu, bo ma on własną kopię danych.
- Zaproszenia, także wygasłe, odwołane i przyjęte, są przechowywane, dopóki istnieje firma. Usunięcie firmy usuwa jej zaproszenia.
- Logi techniczne serwera w domyślnej konfiguracji OpenKSeF mają ograniczony rozmiar i nadpisują się same. Szczegóły w sekcji 8.
- Historia zmian w firmie zostaje, dopóki istnieje firma. Nie ma ustalonego terminu jej usunięcia. Po usunięciu firmy jej historia zostaje już bez powiązania z nią, razem z identyfikatorami, imionami i nazwiskami oraz adresami e-mail osób, które w niej występują. Wpisy bez powiązania z firmą, czyli historia usuniętych firm i historia resetów weryfikacji dwuetapowej, są usuwane automatycznie po 12 miesiącach od zdarzenia, nie od usunięcia firmy. Wpisy starsze niż 12 miesięcy znikają więc wkrótce po usunięciu firmy. Wcześniej historię usuwa właściciel instancji na żądanie (sekcja 8) albo z własnej decyzji.

---

## 7. Twoje prawa

Zgodnie z RODO przysługują Ci następujące prawa:

- **Dostęp** — możesz sprawdzić, jakie dane są przechowywane
- **Sprostowanie** — możesz poprawić nieprawidłowe dane
- **Usunięcie** — możesz zażądać usunięcia konta i danych, zobacz <a href="#usuwanie-konta">Usuwanie konta i danych</a>
- **Przenoszenie** — przy każdej wystawionej fakturze przyjętej w KSeF możesz pobrać XML, UPO i PDF. Od wersji 0.0.41 właściciel, administrator i księgowy firmy pobiorą [eksport faktur](faktury#eksport-faktur): jeden plik ZIP z XML faktur sprzedaży i zakupu, UPO oraz indeksem CSV, za wybrany okres albo za cały czas. O pozostałe dane poproś właściciela instancji
- **Sprzeciw** — możesz sprzeciwić się przetwarzaniu opartemu na prawnie uzasadnionym interesie
- **Cofnięcie zgody** — możesz w dowolnym momencie przestać otrzymywać powiadomienia push: od wersji 1.0.6 aplikacji przełącznikiem **Powiadomienia push** na ekranie **Konto**, w starszych wersjach w sposób opisany w sekcji 4. Od wersji 1.0.9 aplikacja pyta o tę zgodę po zalogowaniu i bez niej nie rejestruje telefonu. Od wersji 1.0.12 cofnięcie zgody wyłącza też bibliotekę Firebase na Androidzie i usuwa w Google token urządzenia i identyfikator instalacji Firebase
- **Skarga** — możesz wnieść skargę do Prezesa Urzędu Ochrony Danych Osobowych

Skargę wnosisz bezpośrednio do Prezesa UODO. W pozostałych sprawach skontaktuj się z właścicielem swojej instancji OpenKSeF.

---

<a id="usuwanie-konta" style={{scrollMarginTop: '5rem'}}></a>

## 8. Usuwanie konta i danych

Aby usunąć konto w OpenKSeF i powiązane z nim dane, wyślij prośbę e-mailem. Nie potrzebujesz do tego aplikacji.

1. Jeśli dostęp do OpenKSeF dała Ci firma lub osoba prowadząca własną instancję, napisz do niej. Autorzy OpenKSeF nie mogą usunąć konta w instancji, której sami nie prowadzą.
2. Jeśli korzystasz z instancji prowadzonej przez autorów OpenKSeF albo nie wiesz, czyja to instancja, napisz na [krystian@mikrut.dev](mailto:krystian@mikrut.dev) z adresu e-mail konta, w temacie „Usunięcie konta OpenKSeF”.

Prośby realizujemy ręcznie. Odpowiadamy w ciągu miesiąca.

**Co usuwamy:** konto (e-mail, imię i nazwisko, identyfikator) i jego kopię w instancji, dostęp do firm innych osób, zarejestrowane urządzenia oraz firmy dodane z tego konta z tokenem lub certyfikatem KSeF, fakturami otrzymanymi, danymi do faktur, fakturami wystawionymi, szablonami faktur, remanentami i zaproszeniami, z wyjątkami poniżej. Jeśli z takiej firmy korzystają też inne osoby albo jesteś jedynym właścicielem firmy, z której korzystają inni, przed usunięciem skontaktujemy się z Tobą: usunięcie firmy odebrałoby ją także im. Usuwamy też firmy dodane z innego konta, do których nikt poza Tobą nie ma dostępu, z tymi samymi danymi i wyjątkami. Przed usunięciem wymienimy je w osobnej wiadomości i usuniemy je dopiero po Twoim potwierdzeniu.

**Zaproszenie bez konta:** jeśli ktoś zaprosił Twój adres e-mail, a nie masz konta, możesz poprosić o usunięcie zaproszenia i Twojego adresu z historii zmian firmy, tak samo jak o usunięcie konta.

**Co może zostać:**

- Remanenty firmy, która zostaje, bo korzystają z niej inne osoby. Nie ma w nich danych Twojego konta, chyba że są w nazwie firmy albo ktoś wpisał je w treść, na przykład jako właściciela towaru.
- Faktura przyjęta na środowisku PRODUKCJA zostaje w KSeF przez okres podany w sekcji 6. Nikt nie może jej stamtąd usunąć. Jej kopię w instancji możemy zachować razem z danymi firmy, do której należy (NIP, nazwa, dane sprzedawcy), i napiszemy o tym w odpowiedzi.
- W historii zmian (sekcja 2), także firm usuniętych razem z kontem, zostają czynność, data i jej przedmiot (np. rola, identyfikator faktury), bez Twojego identyfikatora, imienia i nazwiska oraz adresu e-mail, także jako osoby zaproszonej lub usuniętej z firmy. Faktura oznaczona przez Ciebie jako opłacona zostaje opłacona, bez informacji, kto ją oznaczył.
- Dane w kopiach zapasowych właściciela instancji, do czasu usunięcia tych kopii.
- Logi techniczne serwera. Mogą zawierać Twój identyfikator, adres e-mail, NIP firmy, adres IP i adresy otwieranych stron. Nie usuwamy z nich pojedynczych wpisów. W instancji prowadzonej przez autorów OpenKSeF każda usługa OpenKSeF trzyma najwyżej 30 MB logów, a nowe wpisy zastępują najstarsze. Usługi instancji zapisują mało i zwykle nie osiągają tego limitu. Ich wpisy znikają przy aktualizacji usługi, która usuwa wszystkie jej logi. API, portal i synchronizację faktur aktualizujemy przy każdym wydaniu OpenKSeF. Logowanie, bazę danych i bramę, przez którą przechodzi ruch, aktualizujemy rzadko, więc ich logi mogą zostać nawet przez wiele miesięcy. Relay push zapisuje najwięcej i jego wpisy znikają po około 6 dniach (pomiar z listopada 2026). Limit nie obejmuje serwerów pośredniczących, przez które przechodzi ruch do instancji, w tym Cloudflare. Ich logi też mogą zawierać adres IP i adresy otwieranych stron. Okresu przechowywania tych logów nie zmierzyliśmy. W innych instancjach o okres przechowywania logów zapytaj ich właściciela.
- Korespondencja w sprawie usunięcia konta. Prośbę, potwierdzenie i nasze odpowiedzi przechowujemy przez 1 rok od naszej ostatniej odpowiedzi, aby móc wykazać, że prośbę zrealizowaliśmy. Potem ją usuwamy.
- Lokalna kopia faktur na telefonie. Usuniesz ją, odinstalowując aplikację. Może ją też zawierać kopia zapasowa Androida na Twoim koncie Google i wrócić po ponownej instalacji.

---

## 9. Bezpieczeństwo

- Komunikacja między aplikacją a serwerem odbywa się przez HTTPS.
- Tokeny autoryzacyjne i certyfikaty KSeF (z kluczem prywatnym) są szyfrowane w bazie danych.
- Uwierzytelnianie oparte na OpenID Connect (Keycloak).
- Kod źródłowy jest publicznie dostępny i można go sprawdzić na [GitHubie](https://github.com/open-ksef).

---

## 10. Zmiany w polityce prywatności

O istotnych zmianach w polityce prywatności poinformujemy przez aktualizację tej strony. Data ostatniej aktualizacji znajduje się na górze dokumentu.

---

## 11. Kontakt

W sprawach tej strony i usługi relay:

- E-mail: [krystian@mikrut.dev](mailto:krystian@mikrut.dev)
- GitHub: [github.com/open-ksef](https://github.com/open-ksef)
