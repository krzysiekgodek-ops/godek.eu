# godek.eu (WWW-GODEK) – instrukcja dla Claude

**Rodzaj:** do ustalenia przy migracji (FIRMOWA / PRYWATNA – patrz `C:\Claude\STAN-MIGRACJI.md`) · **Folder:** `C:\Claude\apps\WWW-GODEK`

## Co to jest
Osobista strona Krzyśka „Maker's Bento Box” – wizytówka łącząca kod i rzemiosło: kafelki z aplikacjami
(crmax, YT Pobieracz, Karta Zdrowia, Moje Auto, kalkulatory EBRA) i podstrona „Pracownia Skórzana”. Szczegóły: `SPEC.md`.

## ⚠️ Niezmiennik (nigdy nie wolno tego zepsuć)
Na serwer trafia tylko `public_html/` – nigdy `.env`, `secret/`, `upload/` ani `deploy.py`.
Strona jest statyczna (bez backendu, bez zbierania danych) i działa w trybie jasnym i ciemnym, na telefonie i komputerze.

## Przed rozpoczęciem pracy
1. Przeczytaj `HANDOVER.md` – aktualny stan i otwarte zadania.
2. Przy większych zmianach sprawdź `DECISIONS.md`, żeby nie łamać wcześniejszych ustaleń.
3. Po skończonej sesji zaktualizuj `HANDOVER.md`; nową decyzję dopisz do `DECISIONS.md`.
4. Komenda `cowork` – przeczytaj `INBOX.md`, wykonaj otwarte REQUESTy od Cowork i odpowiedz wpisem (patrz `INBOX.md`).
5. Skill do tej strony: `C:\Claude\skills\godek-website\SKILL.md` (deploy, zdjęcia WebP, galeria z lightboxem).

## Stack
- HTML5 + czysty CSS (CSS Grid, zmienne, `prefers-color-scheme`) + minimalny Vanilla JS – bez frameworków i bez buildu
- Hosting: mydevil.net, serwer **s61**, konto `Pluszek`, katalog `/usr/home/Pluszek/domains/godek.eu/public_html`
- Repo: GitHub `krzysiekgodek-ops/godek.eu` (remote `origin`, konto prywatne); origin na D: jeszcze nie założony (migracja)

## Struktura folderów
```
public_html/   – LUSTRO SERWERA: index.html + style.css + script.js (strona główna),
                 rekodzielo.html/.css/.js (Pracownia Skórzana), img/ (WebP), pliki/ (YT-Pobieracz.exe – poza gitem)
upload/        – oryginały zdjęć (gitignore)
projekty/      – lokalne podglądy wariantów kafelków (gitignore)
secret/        – pliki prywatne (gitignore)
deploy.py      – ręczny deploy SFTP (gitignore, czyta .env)
.github/       – workflow GitHub Actions (obecnie nie działa – patrz HANDOVER)
```

## Komendy
```bash
pip install -r requirements.txt   # paramiko (jednorazowo; do zdjęć także Pillow)
python deploy.py list             # podgląd serwera (bezpieczne)
python deploy.py                  # wgraj CAŁY public_html (nadpisuje, nic nie kasuje)
# podgląd lokalny: otwórz public_html/index.html w przeglądarce
```

## Zasady kodu
- Język interfejsu: polski. Commity: po polsku.
- Nowy kafelek = sekcja w `index.html` + style `.tile--<nazwa>` w `style.css` + wpis w `grid-template-areas`
  we WSZYSTKICH trzech układach (4 kol., tablet 2 kol., telefon 1 kol.).
- Nazwa obszaru siatki nie może być słowem kluczowym CSS (`auto`, `span`, `inherit` itd.) – stąd `mojeauto`.
- Teksty o aplikacjach tylko zgodne z ich `SPEC.md` (np. Moje Auto ma reklamy w wersji web – nie pisać „bez reklam”).
- Zdjęcia tylko jako WebP; oryginały w `upload/`.
- Sekrety tylko w `.env` / `secret/`. Małe, opisowe commity. Nie usuwaj kafelków bez pytania.

## Deploy
Push NIE wdraża (GitHub Actions pada – brak sekretów `SSH_HOST`/`SSH_USER`). Wdrożenie: `python deploy.py`
(albo tylko zmienione pliki przez SFTP z konfiguracją z `deploy.py`). Przed deployem `git status` – skrypt wgrywa
cały `public_html/`. Push robi Krzysiek (`! git push`), hook blokuje push z Claude Code.
