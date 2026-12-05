# godek.eu – decyzje

<!-- Nowe wpisy dodawaj NA GÓRZE -->

## #004 – 2026-12-05 – Deploy ręczny, bo GitHub Actions nie działa
- **Status:** obowiązuje (do czasu dodania sekretów)
- **Decyzja:** stronę wgrywamy `python deploy.py` (albo tylko zmienione pliki przez SFTP). Push na GitHub nie wdraża.
- **Dlaczego:** workflow `Deploy to MyDevil` pada od lipca 2026 – w repo brak sekretów `SSH_HOST` i `SSH_USER`.
- **Odrzucone opcje:** na razie żadne – decyzja Krzyśka: dodać sekrety albo wyłączyć workflow.
- **Konsekwencje:** po każdej zmianie trzeba pamiętać o deployu; `deploy.py` wgrywa cały `public_html/` (także .exe 57 MB).

## #003 – 2026-12-05 – Kafelki aplikacji jako szerokie banery
- **Status:** obowiązuje
- **Decyzja:** każda aplikacja dla ludzi (crmax, YT Pobieracz, Karta Zdrowia, Moje Auto) ma własny szeroki baner
  z kolorem, etykietą (np. „Nowość · Za darmo”), sloganem, opisem, CTA i notką o prywatności/bezpieczeństwie.
  Kalkulatory i narzędzia – jako linki w „Projektach webowych”.
- **Dlaczego:** spójny wzór, łatwo dodać kolejną aplikację; banery odróżniają gotowe produkty od narzędzi.
- **Konsekwencje:** opisy muszą zgadzać się z `SPEC.md` danej aplikacji (np. nie obiecywać „bez reklam”, gdy są).

## #002 – 2026-07-06 – Repo bez źródeł zdjęć, deploy.py i plików .exe
- **Status:** obowiązuje
- **Decyzja:** `upload/`, `deploy.py`, `secret/`, `.env`, `public_html/pliki/*.exe` i `projekty/` są w `.gitignore`.
- **Dlaczego:** oryginały zdjęć i .exe są duże, `deploy.py` zawiera ścieżki serwera, sekrety nie mogą trafić do repo.
- **Konsekwencje:** .exe trafia na serwer tylko przez `deploy.py`; repo nie jest pełną kopią serwera.

## #001 – 2026-07-05 – Wybór stacku
- **Status:** obowiązuje
- **Decyzja:** statyczny HTML + CSS Grid + Vanilla JS, hosting mydevil s61 (konto Pluszek), deploy SFTP.
- **Dlaczego:** prosta wizytówka bez danych – nie potrzebuje frameworka ani buildu; wcześniejszy testowy WordPress usunięty.
- **Odrzucone opcje:** WordPress (ciężki, niepotrzebny), React (zbędny build).
- **Konsekwencje:** edycja bezpośrednio w `public_html/`, podgląd przez otwarcie pliku w przeglądarce.
