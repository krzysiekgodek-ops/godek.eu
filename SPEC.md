# godek.eu – specyfikacja

> Spisane 2026-12-05 ze stanu strony i historii repo (strona działa od 2026-07-05).

## Cel
Osobista wizytówka Krzyśka: pokazuje, co tworzy w kodzie (aplikacje i kalkulatory) i w rzemiośle (skóra, wędzenie, chleb),
oraz kieruje ruch do jego darmowych aplikacji.

## Użytkownicy
- **Odwiedzający** – znajomi, klienci, osoby z linków; chcą szybko zobaczyć, czym Krzysiek się zajmuje, i otworzyć aplikację.
- **Krzysiek** – właściciel; dodaje kafelki nowych aplikacji i zdjęcia prac.

## Funkcje
### Działa
- [x] **Strona główna – bento grid** (2026-07-05) – kafelki: intro, „Projekty webowe” (lista linków), ramiarz.eu, rękodzieło, sztuka kulinarna, stopka.
- [x] **Projekty webowe** – linki: Kalkulator Masarza, Kalkulator Piekarza, Kalkulator Antyram, Portal Ebra, Przycinacz zdjęć, Kreator Kompozycji Kolorów.
- [x] **Banery aplikacji** (szerokie kafelki z gradientem, CTA):
  - crmax.pl (2026-07-22) – „Wypróbuj za darmo”
  - YT Pobieracz (2026-07-22, nowy wygląd 2026-09-25) – pobranie `pliki/YT-Pobieracz.exe` (57 MB, FFmpeg wbudowany), notka o ostrzeżeniu Windows
  - Karta Zdrowia – pacjent.ebra.pl (2026-08-06) – tylko dla znajomych, dostęp na zaproszenie
  - Moje Auto – www.car.ebra.pl (2026-12-05) – za darmo dla wszystkich; bez konta, dane tylko w telefonie, offline, 9 języków
- [x] **Pracownia Skórzana** `rekodzielo.html` (2026-07-06) – galeria 4 kategorii (kabury, portfele, breloczki, notatniki), miniaturki + powiększanie.
- [x] **Motyw jasny/ciemny** – wg systemu + przełącznik w rogu.

### Później
- [ ] Zdjęcie „Sztuka kulinarna” z własnych zdjęć zamiast Unsplash (źródła w `upload/wedzarnia`).

### Poza zakresem (świadomie NIE robimy)
- Backend, formularze, logowanie, zbieranie danych odwiedzających.

## Ekrany
| Ekran | Co zawiera | Akcje użytkownika |
|---|---|---|
| Strona główna `index.html` | bento grid kafelków | otwarcie aplikacji / linków (nowa karta), pobranie YT Pobieracza, przejście do pracowni, zmiana motywu |
| Pracownia Skórzana `rekodzielo.html` | galeria w kategoriach | przełączanie kategorii, powiększanie zdjęć |

## Wygląd
- Styl: „Maker's Bento Box” – zaokrąglone karty, delikatne unoszenie przy najechaniu, ciepłe tło (#f5f3ee jasny / #14120f ciemny), akcent miedziany.
- Banery aplikacji mają własne kolory: crmax – niebieski, YT Pobieracz – fiolet + taśma filmowa, Karta Zdrowia – zieleń, Moje Auto – grafit + bursztyn z pasem jezdni.
- Układ: 4 kolumny (komputer), 2 (tablet ≤ 860 px), 1 (telefon ≤ 560 px). Szanuje `prefers-reduced-motion`.

## Dane
Brak. Strona statyczna, bez cookies i analityki.

## Płatności
Brak – strona i opisywane aplikacje są darmowe.

## Wymagania niefunkcjonalne
- Działa na telefonie i komputerze; dostępność: aria-labele, widoczny focus, kontrast tekstu na banerach.
- Zdjęcia WebP, `loading="lazy"`.
