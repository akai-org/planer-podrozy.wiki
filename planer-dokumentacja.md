## Opis zmiennych:

$w_{k}$ - czas oczekiwania w chwili czasu $k$\
$r_{i, k}$ - zmienna binarna określają, że atrakcja $i$ została odwiedzona w chwili czasu $k$\
$x_{i, j, k}$ - zmienna binarna określająca, że po chwili czasu $k$ przeszliśmy z atrakcji $i$ do atrakcji $j$

## Opis atrybutów
$a_i$- "atrakcyjność" miejsca $i$
$o_i$- czas otwarcia miejsca $i$
$c_i$- czas zamknięcia miejsca $i$
$d_{i, j}$- czas podróży między miejscem $i$, miejscem $j$
$M$- duża liczba rzeczywista
$n$- liczba potencjalnych miejsc do odwiedzenia

## Definicja problemu
$$\min_{r, x, w} -M^2 \sum_{i=1}^n \left( a_i * \sum_{k=1}^n r_{i, k}\right) + M \sum_{i=1}^n\sum_{j=1}^n \left(d_{i, j} * \sum_{k=1}^n x_{i, j, k}\right)+ \sum_{k=1}^n w_k$$

przy ograniczeniach:
$$w_{k}\geq 0$$, dla każdego $k$ należącego do $\{1, 2, ..., n\}$
$$r_{i, j, k}\in\mathbb{B}$$, dla każdego $i$, $j$, $k$ należącego do $\{1, 2, ..., n\}$
$$x_{i, j, k}\in\mathbb{B}$$, dla każdego $i$, $j$, $k$ należącego do $\{1, 2, ..., n\}$
$$\sum_{k=1}^{n} x_{i, i, k} \leq 0$$, dla każdego $i$ należącego do $\{1, 2, ..., n\}$ (brak połączeń własnych- sam ze sobą)
$$x_{i, j, k} \geq r_{i, k} + r_{j, k+1} - 1$$, dla każdego $i$, $j$, $k$ należącego do $\{1, 2, ..., n\}$ (jeżeli w chwili czasu $k$ znajdowaliśmy się w miejscu $i$, a w chwili czasu $k+1$ znajdowaliśmy się w miejscu $j$ to musi występować połączenie z miejsca $i$ do miejsca $j$)
$$\sum_{k=1}^n r_{i, k} \leq 1$$, dla każdego $i$ należącego do $\{1, 2, ..., n\}$ (każda atrakcja może wystąpić na trasie tylko raz)
$$\sum_{i=1}^n r_{i, k} \leq 1$$, dla każdego $k$ należącego do $\{1, 2, ..., n\}$ (w danej chwili czasu możemy znajdować się maksymalnie w jednej atrakcji- ehh jeszcze nie wymyślono bilokacji 😢)
$$\sum_{i=1}^{n} r_{i, k} \leg \sum_{i=1}^n r_{i, k}$$, dla każdego $k$ należącego do $\{2, 3, ..., n\}$ (ograniczenie techniczne, wymuszające zajmowanie w pierwszej kolejności początkowych miejsc w wektorze $r$)



