Obecne procedury przetargowe narażają oferentów na nieuczciwą konkurencję ze strony oferenta mającego dostęp( od jednostki dysponującej ofertami) do treści pozostałych ofert przetargowych lub możliwość manipulacji oferty(np. usunięcia/modyfikacji części oferty).

Można naprawić tą sytuację w banalnie prosty sposób tj. przez **zastąpienie składania oferty składaniem [kryptograficznego skrótu](/kac-/Polska/wiki/Funkcja-skrótu) oferty**.

Przebieg:

1. Tworzymy treść oferty i zapisujemy ją w pliku *oferta.doc*.
2. Używamy [funkcji skrótu](/kac-/Polska/wiki/Funkcja-skrótu) na pliku *oferta.doc* otrzymując skrót *4355a46b19d348dc2f57c046f8ef63d4538ebb936000f3c9ee954a27460dd865*.
3. Składamy skrót *4355a4...* wraz pozostałymi dokumentami( potwierdzenie wpłaty wadium itp.) u ofertobiorcy.
4. Ofertobiorca zamyka listę ofert i publikuje ją, wygląda ona tak:
    1. 4355a46b19d348dc2f57c046f8ef63d4538ebb936000f3c9ee954a27460dd865
    2. 53c234e5e8472b6ac51c1ae1cab3fe06fad053beb8ebfd8977b010655bfdd3c3
    3. 1121cfccd5913f0a63fec40a6ffd44ea64f9dc135c66634ba001d10bcf4302a2
    4. ...
5. Przynosimy plik *oferta.doc* do ofertobiorcy który zapoznaje się z jego treścią i sprawdza czy skrót otrzymanego pliku znajduje się na liście ofert.
6. Ofertobiorca na podstawie specyfikacji przetargu wybiera najlepszego oferenta.

Taka procedura pozwala uniknąć możliwości składania ofert po nieuczciwym zapoznaniu się z pozostałymi ofertami.

Do prawidłowego działania wymaga zobowiązania wszystkich oferentów pod rygorem odpowiedzialności( może nawet karnej) do przekazania ofertobiorcy, w określonym terminie, oryginalnych plików ofert odpowiadających złożonym skrótom. W przeciwnym razie nieuczciwy oferent mógłby bezkarnie unieważniać przetarg lub wygrać go poza regułami przez użycie *ofert słupów*( nieuczciwy oferent składa przez *podmioty słupy* wiele ofert o różnych wartościach a po zamknięciu listy ofert oczekuje na przekazanie plików ofert przez uczciwych oferentów po czym zapoznaje się z nimi i przekazuje ofertobiorcy jedynie tą ze swoich *ofert słupów* która jest dla nieuczciwego oferenta najkorzystniejsza).