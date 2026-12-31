---
sidebar_position: 6
title: Remanent
---

# Remanent

Remanent (spis z natury) to lista towarów i materiałów, które masz na stanie w danym dniu, z ich wartością. OpenKSeF tworzy ją z pozycji faktur zakupu pobranych z KSeF: nazwy, jednostki i ceny są już wpisane. Ty liczysz towar, wpisujesz ilości i drukujesz spis do podpisu.

:::info[Wymagana wersja]
Remanent działa od wersji serwera v0.0.44, tylko w portalu. W aplikacji mobilnej go nie ma.
:::

## Krok po kroku

### 1. Utwórz remanent

1. Wybierz firmę i otwórz w menu **Remanent**, potem kliknij **Nowy remanent**.
2. Ustaw **Datę spisu**. Może być dzisiejsza albo wcześniejsza. Później jej nie zmienisz: przy pomyłce utwórz nowy remanent.
3. W **Zakupy z ostatnich** wybierz 30, 90, 180 lub 365 dni albo wpisz własną liczbę, od 1 do 730. Liczy się data wystawienia faktury.
4. W **Ceny zakupu** wybierz **Netto** albo **Brutto**, zobacz [Netto czy brutto](#netto-czy-brutto).
5. Kliknij **Wczytaj zakupy**. Powstaje szkic, który zapisuje się sam.

![Szkic remanentu: data spisu, okres zakupów, ceny netto, komunikaty o korektach, skróty klawiszowe i lista towarów z polem Na stanie. Dane fikcyjne.](/img/screenshots/portal/stock-count.png)

Towaru brakuje, bo kupiłeś go dawniej? Wybierz dłuższy okres i kliknij **Wczytaj ponownie**. Pozycje oznaczone, zmienione i dodane ręcznie zostają bez zmian.

### 2. Oznacz, co zostało

W polu **Na stanie** wpisz policzoną ilość i naciśnij Enter. Kursor przejdzie do następnego towaru.

| Klawisz | Działanie |
|---------|-----------|
| Enter | zapisuje i przechodzi do następnego wiersza |
| Shift + Enter | zapisuje i wraca do poprzedniego |
| 0 i Enter | **Poszło**: towaru nie ma na stanie |
| C i Enter | **Całość**: zostało wszystko, co kupiono w okresie |
| E | otwiera szczegóły i pole ceny |
| / | przechodzi do wyszukiwarki |
| Esc | cofa wpis |

Usługi, energię i abonamenty oznacz jako **Poszło**. Wiele naraz: wyszukaj je lub wybierz dostawcę i kliknij **Oznacz widoczne jako Poszło**.

### 3. Sprawdź ceny

Kliknij strzałkę przy towarze, aby zobaczyć jego zakupy i zmienić nazwę, jednostkę lub cenę zakupu. Jeśli towar jest dziś wart mniej, niż za niego zapłaciłeś, wpisz też **Cenę rynkową**: wycena użyje niższej, a wydruk pokaże obie.

Zmiana jednostki usuwa ceny, bo dotyczyły starej jednostki. Wpisz je ponownie.

### 4. Dodaj, czego nie ma na liście

Kliknij **Dodaj pozycję** i wpisz nazwę, jednostkę, ilość i cenę w złotych.

Cudzy towar, na przykład w komisie lub użyczony, dodaj z zaznaczonym polem **Towar obcy** i wpisz właściciela. Trafi do spisu bez ceny i nie zmieni sumy.

Pozycji dodanej ręcznie nie można usunąć. Wpisz jej ilość 0, a nie wejdzie do remanentu.

### 5. Zamknij i wydrukuj

1. Kliknij **Zamknij remanent**. Portal nie zamknie go, jeśli towar na stanie nie ma jednostki lub ceny albo brakuje nazwy firmy. **Pokaż braki** prowadzi do tych pól.
2. Sprawdź liczbę nieoznaczonych pozycji. **Nieoznaczone pozycje nie wejdą do remanentu.**
3. Kliknij **Drukuj**. Pobierze się plik PDF.
4. Wydrukuj go, podpisz i przekaż księgowej lub dołącz do dokumentów firmy.

Nowe faktury i korekty nie zmieniają zamkniętego remanentu. Szkic też można wydrukować: ma na każdej stronie napis SZKIC.

### Poprawka po zamknięciu

Kliknij **Otwórz ponownie**. Remanent wróci do szkicu. Po zmianach zamknij go, wydrukuj i podpisz jeszcze raz.

## Kto może zamknąć remanent

| Czynność | Właściciel | Administrator | Księgowy | Pracownik |
|----------|:---:|:---:|:---:|:---:|
| Tworzenie, oznaczanie, zmiana cen, wydruk | tak | tak | tak | tak |
| Zamknięcie, ponowne otwarcie, usunięcie szkicu | tak | tak | tak | nie |

Kilka osób może liczyć jednocześnie. Gdy dwie osoby zmienią to samo pole, zostaje ostatnia zmiana. Zmiany innej osoby zobaczysz po odświeżeniu strony.

Zamknięcie, ponowne otwarcie i usunięcie zapisuje [historia zmian](wspolne-firmy#historia-zmian). Zamkniętego remanentu nie da się usunąć bez ponownego otwarcia. Usunięcie firmy usuwa jej remanenty.

## Skąd bierze się cena

Cena towaru to **cena z ostatniego zakupu** w wybranym okresie, z rabatem z pozycji faktury.

Gdy cena skoczyła o **ponad 20% między kolejnymi zakupami**, towar dostaje osobny wiersz ze starszą ceną i oba wiersze mają oznaczenie **Skok ceny**. Podziel policzoną ilość między nie. Zakup w cenie zbliżonej do jednego z wierszy dołącza do niego.

| Zakupy od najnowszego | Wiersze w remanencie |
|-----------------------|----------------------|
| 62,00, 58,00, 45,00, 43,00 zł | dwa: 62,00 zł (dwa nowsze zakupy) i 45,00 zł (dwa starsze) |
| 130,00, 118,00, 107,00, 97,00, 88,00 zł | jeden: 130,00 zł |

W drugim przykładzie cena rosła powoli, bez skoku. **Cały wiersz jest wtedy wyceniony po ostatniej cenie**, czyli 130,00 zł, także sztuki kupione po 88,00 zł.

:::caution[Uzgodnij z księgową]
Wycena po ostatniej cenie to uproszczenie OpenKSeF, a nie zasada zapisana w przepisach. Rozporządzenie nie mówi, jak wycenić ten sam towar kupiony po różnych cenach. Zapytaj księgową, czy możesz tak wycenić swój remanent. Każdą cenę możesz zmienić ręcznie.
:::

## Netto czy brutto

- **Netto**, jeśli odliczasz VAT od tych zakupów.
- **Brutto**, jeśli nie odliczasz VAT, na przykład korzystasz ze zwolnienia.

Wynika to z definicji ceny zakupu: to cena pomniejszona o VAT podlegający odliczeniu ([§ 2 pkt 2 rozporządzenia, Dz.U. 2025 poz. 1299](https://api.sejm.gov.pl/eli/acts/DU/2025/1299/text.pdf)). Jeśli odliczasz tylko część VAT, zapytaj księgową.

Wybór możesz zmienić w szkicu. Portal przeliczy ceny z faktur, a wpisane ręcznie zostawi.

## Co sprawdzić ręcznie

- **Korekty.** Nie zmieniają ilości ani cen. Portal pokazuje ich listę, a przy towarze z korekty **Korekta - sprawdź cenę**.
- **Waluta obca.** Portal pokazuje cenę z faktury, ale jej nie przelicza. Wpisz cenę w złotych. O kurs zapytaj księgową.
- **Faktury bez wczytanych pozycji**, w tym zaliczkowe. Portal pokazuje ich listę. Jeśli masz ten towar na stanie i nie ma go w spisie, dodaj go ręcznie.
- **Rabaty i zwroty w osobnych pozycjach** z kwotą lub ilością poniżej zera. Są pominięte, portal pokazuje faktury.
- **Towar spoza KSeF:** paragony, faktury zagraniczne poza KSeF, zakupy sprzed najstarszej faktury w OpenKSeF, towar dostarczony przed dniem spisu z fakturą wystawioną później. Dodaj go ręcznie.
- **Usługi i koszty.** Portal nie odróżnia ich od towarów. Oznacz je jako **Poszło**.
- **Ten sam towar pod dwiema nazwami** lub w dwóch jednostkach ma osobne wiersze.
- **Własne wyroby, półwyroby i produkcja w toku** wycenia się inaczej, według kosztów wytworzenia. OpenKSeF ich nie liczy.

## Co mówią przepisy

:::info[Podatkowa księga przychodów i rozchodów (KPiR)]
Podstawa: [rozporządzenie w sprawie prowadzenia KPiR, Dz.U. 2025 poz. 1299](https://api.sejm.gov.pl/eli/acts/DU/2025/1299/text.pdf). Stan na 31 grudnia 2026 r. To nie jest porada podatkowa.

- **Kiedy (§ 20 ust. 1 i 2):** na 1 stycznia, na koniec roku podatkowego, na dzień rozpoczęcia działalności w ciągu roku, przy utracie w ciągu roku prawa do ryczałtu, zmianie wspólnika lub proporcji udziałów i przy likwidacji. Spis na 31 grudnia zastępuje spis na 1 stycznia.
- **Wycena (§ 22 ust. 7):** najpóźniej 14 dni od dnia zakończenia spisu. Portal liczy ten termin od daty spisu.
- **Co musi zawierać (§ 21 ust. 2):** nazwę firmy lub imię i nazwisko właściciela, datę, numer pozycji, szczegółowe określenie towaru, jednostkę miary, ilość, cenę jednostkową, wartość, łączną wartość, klauzulę „Spis zakończono na pozycji ...” i podpis właściciela (wspólników).
- **Ceny (§ 22 ust. 1 i 8):** cena zakupu lub nabycia albo cena rynkowa z dnia spisu, jeśli jest niższa. Przy niższej wycenie pokazuje się także cenę zakupu.
- **Towar obcy (§ 21 ust. 3):** tylko ilość i właściciel, bez wyceny.
- **Przechowywanie:** do przedawnienia podatku, czyli 5 lat od końca roku, w którym upłynął termin jego płatności ([art. 86 § 1 i art. 70 § 1 Ordynacji podatkowej, Dz.U. 2026 poz. 622](https://api.sejm.gov.pl/eli/acts/DU/2026/622/text.pdf)). Trzymaj podpisany wydruk, nie tylko remanent w portalu.
:::

OpenKSeF nie wpisuje remanentu do KPiR i nie pomniejsza jego wartości o nieopłacone zakupy (§ 22 ust. 5). To zadanie dla Ciebie lub księgowej. Firmy z pełną księgowością (księgi rachunkowe) mają inne przepisy, których ta strona nie opisuje.
