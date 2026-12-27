# gracha-pelican-eggs

Repozytorium własnych definicji [Eggs](https://pelican.dev/docs) dla Panelu Pelican.

## Struktura

```text
eggs/
  <kategoria>/
    <nazwa-egg.json>
```

Przykład:

```text
eggs/minecraft/example-server.json
```

## Dodawanie własnego Egg

1. Umieść plik JSON Egg w odpowiednim katalogu pod `eggs/`.
2. Nadaj plikowi opisową, małą nazwę bez spacji, np. `my-server.json`.
3. W pliku ustaw prawidłowe Docker Images, zmienne, komendy instalacyjne i startowe.
4. Odsłaniaj Egg bezpośrednim URL `raw.githubusercontent.com`, np:

   ```text
   https://raw.githubusercontent.com/gracha-pelican/gracha-pelican-eggs/main/eggs/minecraft/example-server.json
   ```

5. Zatwierdź i wypchnij zmianę na gałąź `main`.

## Import w Pelican

W panelu Pelican przejdź do **Nests > Import Egg** i podaj URL bezpośredni do pliku JSON albo zaimportuj plik ręcznie.

## Wymagania dla Egg

- Plik musi być poprawnym JSON-em zgodnym ze schematem Egg Pelicana/Pterodactyla.
- Nie zapisuj haseł, tokenów, kluczy API ani prywatnych adresów URL.
- Dodawaj zmienne użytkownika z czytelnymi nazwami i opisami.
- Sprawdzaj instalację i uruchomienie serwera przed publikacją.
- Powinno być możliwe podanie sensownych wartości domyślnych dla zmiennych.
