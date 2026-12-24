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
pracować dalej. Liczba i data liczenia są na górze strony.

![Liczba klientów w segmencie i przycisk liczenia](images/segment-count.png)

"Show customers" otwiera listę klientów z tego segmentu w zwykłej siatce klientów Magento. Możesz ją
dalej filtrować, wyeksportować albo użyć na niej akcji Magento. Tę samą listę otworzysz też filtrem
"Ordo Segment" w **Klienci → Wszyscy klienci**.

![Lista klientów z segmentu "Best customers"](images/segment-customers.png)

## Akcje zbiorcze

Na stronie edycji segmentu, poniżej warunków, możesz od razu wykonać coś na wszystkich obecnych
członkach segmentu — dodać lub usunąć tag, dodać punkty, przyznać punkty lojalnościowe,
przypisać handlowca albo zmienić grupę klientów — bez konieczności tworzenia osobnej kampanii.
Ordo prosi o potwierdzenie i podaje liczbę klientów, jeśli segment był już policzony.

Zmiana grupy wpływa na ceny i podatki klienta, dlatego widzą ją tylko administratorzy, którzy mogą
zarządzać klientami. Wykonuje się w tle: około 13 minut na 10 000 klientów.

![Akcje zbiorcze w segmencie](images/segment-bulk-actions.png)

## Usuwanie segmentu

Segmentu, z którego korzysta kampania, inny segment, grupa reklamowa albo reguła koszyka, nie da się
usunąć przez pomyłkę. Ordo pokaże, gdzie jest używany.

## Nakładanie się segmentów

Osobne narzędzie, w którym wybierasz dwa segmenty i sprawdzasz, ilu klientów należy jednocześnie
do obu — przydatne, żeby nie wysyłać tej samej promocji dwa razy do tych samych osób z różnych
kampanii.

![Porównanie dwóch segmentów](images/segment-overlap.png)

## Segment w reklamach

Na ekranie **Ad Audiences** wybierasz segment i platformę (Google Ads lub Meta). Ordo wysyła tam klientów
segmentu i regularnie odświeża listę, więc możesz kierować do nich reklamy albo ich z reklam wykluczyć.
Siatka pokazuje, kiedy lista była ostatnio wysłana i czy się udało.

![Grupy odbiorców reklam](images/ad-audiences.png)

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
The number and the time of the count are at the top of the page.

![Number of customers in a segment and the button that counts them](images/segment-count.png)

"Show customers" opens the customers of the segment in Magento's usual customer grid. You can filter it
further, export it or use Magento's actions on it. The "Ordo Segment" filter in **Customers → All
Customers** opens the same list.

![Customers of the "Best customers" segment](images/segment-customers.png)

## Bulk actions

On the segment edit page, below the conditions, you can act on every current member right away:
add or remove a tag, add score points, give loyalty points, assign a sales rep or change the customer
group — no need to build a separate campaign just for that. Ordo asks you to confirm and tells you the
number of customers if the segment has been counted.

The customer group decides about prices and taxes, so only admins who may manage customers see that action.
It runs in the background: about 13 minutes for 10,000 customers.

![Bulk actions in a segment](images/segment-bulk-actions.png)

## Deleting a segment

A segment used by a campaign, another segment, an ad audience or a cart price rule can't be deleted by
accident. Ordo lists where it is used.

## Segment overlap

A separate tool where you pick two segments and see how many customers belong to both at once —
useful for avoiding sending the same promotion twice to the same people from different campaigns.

![Two segments compared](images/segment-overlap.png)

## A segment in your ads

On the **Ad Audiences** screen you choose a segment and a platform (Google Ads or Meta). Ordo sends the
customers of the segment there and keeps the list up to date, so you can show them ads or leave them out.
The grid shows when the list was last sent and whether it worked.

![Ad audiences](images/ad-audiences.png)
