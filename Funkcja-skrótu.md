**Funkcja skrótu** jest narzędziem zamiany dowolnie dużych danych( np. tesktu) w krótki ciąg znaków.

Dla przykładu tekst:

> Ja, Adam Kowalski, wykonam przedmiot przetargu XYZ23112 w terminie 30 dni za 15325 zł( słownie piętnaście tysięcy trzysta dwadzieścia pięć złotych)

> ...

> ( szczegóły oferty przetargowej)

> ...

funkcja skrótu [SHA-256](http://pl.wikipedia.org/wiki/SHA-2) zamieni na:
> 14d302f845aed2799bd38c0f0d92d546f5f8a498828e04eb7417f64656168e19

Ze skrótu *14d302f845aed2799bd38c0f0d92d546f5f8a498828e04eb7417f64656168e19* nie można odwtworzyć oryginalnego tekstu, nie jest również praktycznie możliwe by utworzyć inny tekst, lub zmodyfikować oryginalny, w ten sposób by dał taką samą skróconą wartość( tj. *14d302...*).

====
Wykorzystanie:
* [Uczciwy przetarg](../wiki/Uczciwy-przetarg)