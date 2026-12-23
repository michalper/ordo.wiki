[Polski](#polski) | [English](#english)

# Polski

# Segmenty

Segment to zapisany, wielokrotnego użytku zestaw warunków opisujących grupę klientów — np. "VIP-i,
którzy wydali ponad 1000 zł" albo "klienci, którzy nie kupowali od 60 dni". Zamiast odtwarzać te
same warunki w każdej kampanii, tworzysz segment raz i podpinasz go przez warunek "Is in a segment".

## Lista i formularz

![Siatka segmentów](images/segments-grid.png)

W formularzu ustawiasz nazwę, czy segment jest aktywny, i warunki zapisane zwykłymi zdaniami, np.
"Spent at least 1000 in total". Kliknięcie w "and" lub "or" między warunkami zmienia, czy muszą być
**spełnione wszystkie**, czy **wystarczy jeden**. Warunki są prawie takie same jak w kampaniach (tag,
minimalna suma zamówień, wynik punktowy, dni od ostatniego zamówienia, przynależność do innego
segmentu, zakupiony produkt/kategoria i więcej) — możesz też zagnieżdżać grupy warunków jedna
w drugiej dla bardziej złożonej logiki.

![Formularz segmentu "Best customers" z dwoma warunkami i grupą](images/segment-edit-form.png)

Warunek dodajesz z menu:

![Menu wyboru warunku](images/segment-condition-menu.png)

## Ilu jest klientów

Segment liczy się po zapisaniu, potem mniej więcej raz na godzinę. "Count customers" liczy go od razu,
również dla zmian, których jeszcze nie zapisano. Liczenie działa w tle, więc możesz w tym czasie
pracować dalej. "Show customers" otwiera listę klientów z tego segmentu.

## Akcje zbiorcze

Na stronie edycji segmentu, poniżej warunków, możesz od razu wykonać coś na wszystkich obecnych
członkach segmentu — dodać lub usunąć tag, dodać punkty, przyznać punkty lojalnościowe
albo przypisać handlowca — bez konieczności tworzenia osobnej kampanii. Przed
wykonaniem zobaczysz, ilu klientów to dotyczy, i musisz to potwierdzić.

![Akcje zbiorcze w segmencie](images/segment-bulk-actions.png)

## Nakładanie się segmentów

Osobne narzędzie, w którym wybierasz dwa segmenty i sprawdzasz, ilu klientów należy jednocześnie
do obu — przydatne, żeby nie wysyłać tej samej promocji dwa razy do tych samych osób z różnych
kampanii.

---

# English

# Segments

A segment is a saved, reusable set of conditions describing a group of customers — e.g. "VIPs who
spent over $1000" or "customers who haven't ordered in 60 days." Instead of rebuilding the same
conditions in every campaign, you build the segment once and reference it via the "Is in a segment"
condition.

## List and form

![Segments grid](images/segments-grid.png)

In the form you set the name, whether the segment is active, and the conditions, written as plain
sentences such as "Spent at least 1000 in total". Clicking "and" or "or" between them switches between
**all must match** and **any one is enough**. Conditions are almost the same as in
campaigns (tag, minimum order total, score, days since last order, membership in another segment,
purchased product/category, and more) — you can also nest groups of conditions inside each other
for more complex logic.

![Segment form for "Best customers" with two conditions and a group](images/segment-edit-form.png)

You add a condition from a menu:

![Menu for choosing a condition](images/segment-condition-menu.png)

## How many customers

A segment is counted after you save it, then about once an hour. "Count customers" counts it right away,
also for changes you haven't saved yet. Counting runs in the background, so you can keep working.
"Show customers" opens the list of customers in the segment.

## Bulk actions

On the segment edit page, below the conditions, you can act on every current member right away:
add or remove a tag, add score points, give loyalty points or assign a sales rep — no need to build a separate campaign just for that.
Before it runs, you see how many customers it affects and confirm it.

![Bulk actions in a segment](images/segment-bulk-actions.png)

## Segment overlap

A separate tool where you pick two segments and see how many customers belong to both at once —
useful for avoiding sending the same promotion twice to the same people from different campaigns.
