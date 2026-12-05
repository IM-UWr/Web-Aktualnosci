# Web-Aktualnosci

Aktualności i obrony doktorskie — treści strony Instytutu Matematycznego UWr.

**Edycja:** https://app.pagescms.org/github/IM-UWr/Web-Aktualnosci/main (Pages CMS). Redaktor: „Continue with email” i adres,
na który przyszło zaproszenie (konto GitHub niepotrzebne); administrator: „Continue with GitHub”. Gdy link nie działa:
https://app.pagescms.org → zaloguj się → wybierz to repozytorium.
Po zapisaniu zmiany strona przebuduje się sama w ciągu kilku minut (automat `.github/workflows/powiadom.yml`
wysyła sygnał do [IM-UWr/Web-Core](https://github.com/IM-UWr/Web-Core), które buduje i publikuje całą stronę).

**Uwaga:** repozytorium jest publiczne — wszystko, co tu trafi (także usunięte później pliki w historii zmian),
jest jawne. Wpis jest widoczny na stronie od razu po zapisaniu (nie ma wersji roboczych).

Ścieżki plików są takie same jak w Web-Core (`src/content/…`, `src/data/…`, `public/pliki/…`) — Web-Core przed
budowaniem nakłada na siebie zawartość wszystkich repozytoriów treści.
