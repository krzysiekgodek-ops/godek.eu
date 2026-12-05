# godek.eu – handover

**Ostatnia aktualizacja:** 2026-12-05
**Wersja produkcyjna:** https://godek.eu (wdrożona 2026-12-05, stan `public_html/` z commitu `d81032f`)

## Stan obecny
### ✅ Działa
- Strona główna (bento grid) z banerami: crmax, YT Pobieracz, Karta Zdrowia, **Moje Auto** (nowy, 2026-12-05).
- Podstrona Pracownia Skórzana (`rekodzielo.html`), motyw jasny/ciemny, układ 4/2/1 kolumny.
- Serwer wyrównany z repo – pełny `python deploy.py` 2026-12-05.

### 🔧 W trakcie
- Nic.

### 🐛 Znane problemy
- **GitHub Actions „Deploy to MyDevil” pada przy każdym pushu** – brak sekretów `SSH_HOST` i `SSH_USER` w repo
  (log: puste pola server/username). README i skill `godek-website` opisują push jako wdrożenie – to nieaktualne.
- Kafelek „Sztuka kulinarna” używa zdjęcia z Unsplash (zewnętrzny serwer).

## Następne kroki (kolejność = priorytet)
1. Krzysiek: dodać w GitHubie sekrety `SSH_HOST` = `s61.mydevil.net` i `SSH_USER` = `Pluszek` (i sprawdzić `SSH_PASS`)
   ALBO zdecydować o wyłączeniu workflow; potem poprawić README i skill.
2. Migracja wg `STAN-MIGRACJI.md`: ustalić FIRMOWA/PRYWATNA, założyć origin na D:, przenieść folder.
3. Opcjonalnie: własne zdjęcie w „Sztuce kulinarnej” (WebP z `upload/wedzarnia`).

## Ważne do zapamiętania
- Nazwa obszaru siatki CSS nie może być słowem kluczowym – `grid-area: auto` psuje układ (dlatego `mojeauto`).
- `deploy.py` wgrywa cały `public_html/`, z niezacommitowanymi zmianami włącznie – przed deployem `git status`.
- `deploy.py clean` kasuje cały katalog na serwerze – używać tylko świadomie.
- Push tylko jako `krzysiekgodek-ops` (inaczej 403); hook blokuje `git push` z Claude Code.
- Konta/usługi: mydevil s61, konto `Pluszek`; GitHub `krzysiekgodek-ops/godek.eu` – bez haseł!

## Historia sesji
- **2026-12-05** – Kafelek Moje Auto (www.car.ebra.pl), wykryty niedziałający deploy z GitHub Actions, pełny deploy ręczny, założone pliki startowe.
- **2026-09-25** – YT Pobieracz: nowy wygląd i wersja z FFmpeg; Karta Zdrowia: dopisek „tylko dla znajomych”.
- **2026-08-06** – Kafelek Karta Zdrowia.
- **2026-07-22** – Baner crmax, kafelek YT Pobieracz; 2026-07-30 link do Kalkulatora Antyram.
- **2026-07-05/06** – Start strony (bento + deploy SFTP), Pracownia Skórzana z galerią.
