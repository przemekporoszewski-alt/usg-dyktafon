# Dyktafon opisów USG

Aplikacja (PWA) dla lekarza weterynarii: wgrywa opis badania USG, nagrywa dyktowane uwagi, transkrybuje je **na urządzeniu** (Whisper w przeglądarce) i z pomocą Claude proponuje poprawki do opisu.

- Nagrania i opisy zapisywane są tylko lokalnie (IndexedDB przeglądarki), nigdy w chmurze ani w tym repozytorium.
- Do AI trafia wyłącznie tekst (opis + transkrypcja).
- Klucz API Anthropic wpisuje się w Ustawieniach aplikacji; zostaje w przeglądarce.
