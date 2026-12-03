# notion-raport

Skill dla Claude Code i innych narzędzi obsługujących format Agent Skills. Tworzy lub aktualizuje w Notion uporządkowaną dokumentację projektu: raport wdrożenia, notatki, audyty, specyfikacje oraz bazę zadań z widokiem Kanban.

## Co robi

- analizuje repozytorium bez zgadywania stanu projektu;
- zbiera informacje o stacku, środowiskach, repozytorium i postępie prac;
- tworzy lub aktualizuje stronę projektu w Notion;
- tworzy podstronę raportu wdrożenia;
- przenosi wskazane specyfikacje i audyty;
- prowadzi zadania w bazie danych Notion, a nie w luźnych podstronach;
- organizuje widoki Kanban i tabelę, jeśli integracja Notion udostępnia odpowiednie operacje;
- unika kopiowania haseł, tokenów i sekretów do Notion.

## Wymagania

1. **Claude Code** lub inne środowisko obsługujące skills w formacie `SKILL.md`.
2. **Dostęp do repozytorium projektu** — lokalnego lub w środowisku, w którym działa agent.
3. **Integracja Notion** skonfigurowana w środowisku agenta, np. przez Notion MCP.
4. Integracja musi udostępniać operacje potrzebne do wyszukiwania i edycji stron Notion. Tworzenie baz danych, widoków i zmiana kolejności bloków zależą od możliwości konkretnej integracji.

> Sam skill nie łączy się z Notion i nie zapewnia dostępu do workspace. Opisuje agentowi sposób pracy z narzędziami, które musisz skonfigurować osobno.

## Instalacja w Claude Code

### Instalacja globalna

```bash
git clone https://github.com/<OWNER>/notion-raport.git ~/.claude/skills/notion-raport
```

Zamień `<OWNER>` na nazwę właściciela repozytorium GitHub.

Skill będzie dostępny we wszystkich projektach użytkownika jako:

```text
/notion-raport
```

### Instalacja tylko w jednym projekcie

W katalogu repozytorium projektu:

```bash
mkdir -p .claude/skills
git clone https://github.com/<OWNER>/notion-raport.git .claude/skills/notion-raport
```

Skill będzie dostępny w tym projekcie. Katalog `.claude/skills/` możesz dodać do repozytorium projektu, jeśli chcesz współdzielić go z zespołem.

### Aktualizacja

Dla instalacji globalnej:

```bash
git -C ~/.claude/skills/notion-raport pull
```

Dla instalacji projektowej:

```bash
git -C .claude/skills/notion-raport pull
```

## Użycie

Przykłady:

```text
/notion-raport LBS
/notion-raport Awaystands
/notion-raport WPKeep bez haseł, uwzględnij audyt SEO
/notion-raport Sklep XYZ uwzględnij migrację produktów i status integracji ERP
```

Jeśli nie podasz strony nadrzędnej, skill domyślnie szuka w Notion strony `Projekty`. Możesz wskazać inną stronę nadrzędną w poleceniu, np.:

```text
/notion-raport LBS umieść pod stroną Klienci
```

Jeśli istnieje kilka pasujących stron, agent powinien poprosić o wybór zamiast zgadywać.

## Konfiguracja Notion

Skonfiguruj integrację Notion zgodnie z dokumentacją używanego klienta MCP/środowiska agenta. Nadaj jej tylko uprawnienia potrzebne do pracy z docelowymi stronami i bazami.

Skill nie zakłada konkretnego zestawu nazw narzędzi Notion. Agent powinien sprawdzić narzędzia dostępne w bieżącej sesji i dopasować ich możliwości do operacji opisanych w `SKILL.md`.

Jeśli integracja nie obsługuje np. tworzenia widoków board albo zmiany kolejności bloków, agent ma to zgłosić. Nie powinien udawać, że wykonał operację ani zastępować bazy zadań listą stron.

## Bezpieczeństwo

- Nie umieszczaj haseł, tokenów, kluczy API ani innych sekretów w Notion.
- Nie kopiuj zawartości plików `.env` do raportu.
- W raporcie można wskazać nazwy zmiennych środowiskowych i lokalizację konfiguracji, bez ich wartości.
- Nie udostępniaj danych osobowych klientów ani dumpów baz danych.
- Przed użyciem sprawdź uprawnienia integracji Notion.

## Struktura repozytorium

```text
notion-raport/
├── SKILL.md
├── README.md
├── LICENSE
└── .gitignore
```

## Licencja

MIT. Szczegóły w pliku `LICENSE`.
