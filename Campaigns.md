[Polski](#polski) | [English](#english)

# Polski

# Kampanie

Kampania to reguła w stylu **"gdy zdarzy się X, i jeśli spełniony jest warunek Y, zrób Z"**.
Przykład: gdy klient porzuci koszyk (X), a wartość koszyka wynosi co najmniej 100 zł (Y), wyślij
mu e-mail z przypomnieniem po godzinie (Z).

## Lista kampanii

![Siatka kampanii](images/campaigns-grid.png)

Widzisz tu wszystkie swoje kampanie, czy są włączone, i jakie mają wyzwalacze. Możesz je masowo
włączać/wyłączać/usuwać, a przyciskiem u góry — zaimportować gotową kampanię. Filtr "Triggers"
pozwala wybrać wyzwalacz z listy.

## Co może wyzwolić kampanię

- Klient złożył zamówienie
- Zamówienie klienta zostało odwołane (w adminie, przez REST/SOAP, albo odrzucenie zamówienia
  czekającego na akceptację)
- Klient się zarejestrował
- Klientowi dodano tag (ręcznie albo automatycznie przez inną funkcję)
- Klient porzucił koszyk
- Klient przeglądał produkt, ale nic nie kupił
- Klient nic nie zamówił od N dni (sam ustalasz próg dla każdej takiej kampanii — możesz mieć
  kilka różnych kampanii win-back dla różnych okresów nieaktywności)
- Anonimowy odwiedzający dostał tag (np. na podstawie zachowania na stronie)
- Wynik punktowy klienta przekroczył próg
- Klient wszedł do segmentu albo z niego wypadł. Zmianę widać przy liczeniu segmentu, mniej więcej
  raz na godzinę. Pierwsze liczenie po utworzeniu lub edycji segmentu niczego nie uruchamia, więc
  nowy segment nie wyśle od razu wiadomości do wszystkich — zobacz [Segmenty](Segments)
- Konkretna data/godzina, albo harmonogram cykliczny (np. co poniedziałek)
- Sygnał z zewnętrznego systemu (ERP/CRM), jeśli macie taką integrację
- Cena obserwowanego produktu spadła, albo produkt wrócił na stan
- Minęła ustalona liczba dni od zamówienia — czas poprosić o recenzję
- Osoba polecona przez klienta złożyła swoje pierwsze zamówienie (trigger trafia do
  polecającego, nie do nowego klienta) — zobacz [Program poleceń](Referral-Program)

Jedna kampania może mieć kilka wyzwalaczy naraz — każdy z nich prowadzi do tego samego zestawu
warunków i akcji.

## Kreator wizualny (Flow)

Edycja kampanii otwiera graficzną kanwę: bloki wyzwalaczy, warunków i akcji, które przeciągasz z
palety po lewej i łączysz liniami. Zasada jest prosta: **każdy wyzwalacz musi prowadzić aż do
jakiejś akcji** — jeśli zostawisz coś niepodłączone, kanwa podświetli to na czerwono i nie pozwoli
zapisać, dopóki nie poprawisz.

Schemat zapisuje każdy przycisk zapisu na stronie: **Save Campaign**, **Save & Continue Edit** i
**Apply flow to form & Save**.

![Kanwa Flow — kampania "Gift for big orders": wyzwalacz "Order Placed", dwa warunki i akcja "Send Email"](images/flow-canvas.png)

Wyzwalacz, warunek albo akcję wybierasz z menu podzielonego na grupy, z wyszukiwarką:

![Menu wyboru wyzwalacza](images/flow-trigger-menu.png)

Kilka przydatnych funkcji kanwy:
- **Cofnij/ponów** (Ctrl+Z / Ctrl+Shift+Z) — jeśli coś przypadkiem przesuniesz albo usuniesz.
- **Duplikowanie bloku** — kopiuje ustawienia bez kopiowania połączeń, przydatne przy podobnych
  wariantach.
- **Wyślij test** — na blokach e-mail/SMS/WhatsApp możesz od razu wysłać testową wiadomość do
  siebie, zanim uruchomisz kampanię na prawdziwych klientach.

### Warunki, które możesz ustawić

Np.: klient ma konkretny tag, suma jego zamówień przekracza kwotę, jego wynik punktowy jest
wystarczająco wysoki, minęło (albo nie minęło) tyle dni od ostatniego zamówienia, klient jest
w top N% pod względem wydatków/częstotliwości zamówień, klient należy (albo nie należy) do danego
segmentu, klient kupił konkretny produkt/kategorię. Warunek "Is in a counted segment" korzysta z listy
z ostatniego liczenia segmentu, zamiast sprawdzać wszystkie jego warunki od nowa. Warunki można łączyć: "wszystkie muszą być
spełnione" (AND) albo "wystarczy jeden" (OR) — a nawet zagnieżdżać grupy jedno w drugim (np. "ma
tag VIP ORAZ (wynik ≥ 999 LUB wydał ≥ 1000 zł)").

![Menu wyboru warunku w kampanii](images/flow-condition-menu.png)

### Akcje, które może wykonać kampania

Dodaj tag, wyślij e-mail (opcjonalnie o najlepszej porze dla danego klienta — patrz niżej),
wygeneruj kupon, pokaż popup na stronie, dodaj punkty lojalnościowe, dodaj rekomendacje
produktowe, wstaw dynamiczną treść do maila, wygeneruj treść lokalnym modelem AI (Ollama —
żadne dane klienta nie wychodzą poza Twój sklep), wyślij SMS, wyślij trwałe powiadomienie na
stronie, wyślij ankietę NPS, wyślij WhatsApp, wyślij powiadomienie push, podziel ruch na dwa
warianty (test A/B), albo wywołaj zewnętrzny system przez webhook.

![Menu wyboru akcji](images/flow-action-menu.png)

### Wysyłka o najlepszej porze dla klienta

Przy akcji "Wyślij e-mail" możesz włączyć opcję wysyłki o optymalnej porze — system sprawdza,
o której godzinie dany klient najczęściej otwiera/klika w Twoje maile (na podstawie jego własnej
historii) i czeka z wysyłką do tej pory, zamiast wysyłać od razu. Potrzeba minimum kilku
zarejestrowanych otwarć/kliknięć tego klienta, żeby to zadziałało — jeśli danych jest za mało,
e-mail po prostu idzie od razu, tak jak dotychczas.

## Zamówienia bez konta (goście)

Kampanie, które ruszają po złożeniu, wysłaniu, anulowaniu albo zwrocie zamówienia, mogą działać też
dla gości. Domyślnie jest to wyłączone. Włączysz to w **Sklepy → Konfiguracja → Ordo Automation →
Orders Placed Without an Account**.

![Ustawienie kampanii dla zamówień gości](images/guest-campaigns-config.png)

- Włączenie obejmuje też kampanie, które już masz. Przejrzyj je najpierw.
- E-mail marketingowy dostaje tylko gość zapisany do newslettera. Informacje o zamówieniu dostaje
  każdy, kto się nie wypisał.
- W każdym e-mailu jest link do wypisania się.
- Akcje, które wymagają konta, na przykład tagi i punkty, nic dla gościa nie robią.

Warunek **Order of a guest or a customer** ogranicza kampanię do jednej z tych grup. Przykład:
zaproś do założenia konta tylko tych, którzy kupili bez niego.

![Kampania tylko dla zamówień bez konta](images/flow-guest-condition.png)

## Kalendarze

Dwa osobne widoki: **Oś czasu akcji kampanii** pokazuje względne opóźnienia (np. "60 minut po
triggerze"), a **Zaplanowany kalendarz kampanii** to prawdziwa siatka miesięczna dla kampanii
uruchamianych o konkretnej dacie/cyklicznie.

![Oś czasu akcji kampanii](images/campaign-timeline.png)

---

# English

# Campaigns

A campaign is a rule shaped like **"when X happens, and condition Y is true, do Z."** Example:
when a customer abandons their cart (X), and the cart is worth at least $100 (Y), send them a
reminder email an hour later (Z).

## Campaign list

![Campaigns grid](images/campaigns-grid.png)

You'll see every campaign here, whether it's enabled, and its trigger(s). You can bulk enable/
disable/delete them, and the button at the top lets you import a ready-made campaign. The "Triggers"
filter is a list to choose from.

## What can trigger a campaign

- Customer placed an order
- Customer's order was canceled (from the admin, via REST/SOAP, or by rejecting an order that was
  waiting for approval)
- Customer registered
- Customer got a tag (added manually, or automatically by another feature)
- Customer abandoned a cart
- Customer browsed a product but never ordered
- Customer hasn't ordered in N days (you set the threshold per campaign — so you can run several
  different win-back campaigns for different inactivity windows)
- An anonymous visitor got a tag (e.g. based on on-site behavior)
- A customer's score crossed a threshold
- Customer joined a segment or left it. Changes are noticed when the segment is counted, about once
  an hour. The first count after a segment is created or edited starts nothing, so a new segment
  doesn't message everybody in it at once — see [Segments](Segments)
- A specific date/time, or a recurring schedule (e.g. every Monday)
- A signal from an external system (ERP/CRM), if you have that integration set up
- A watched product's price dropped, or it came back in stock
- A set number of days have passed since an order — time to ask for a review
- Someone the customer referred placed their first order (the trigger targets the referrer, not
  the new customer) — see [Referral Program](Referral-Program)

One campaign can have several triggers at once — every one of them leads into the same shared
conditions and actions.

## Visual builder (Flow)

Editing a campaign opens a graphical canvas: trigger, condition, and action blocks you drag from
the palette on the left and connect with lines. The rule is simple: **every trigger must lead all
the way to an action** — if you leave something disconnected, the canvas highlights it in red and
won't let you save until you fix it.

Every save button on the page saves the canvas: **Save Campaign**, **Save & Continue Edit** and
**Apply flow to form & Save**.

![Flow canvas — the "Gift for big orders" campaign: an "Order Placed" trigger, two conditions and a "Send Email" action](images/flow-canvas.png)

You pick a trigger, condition or action from a grouped menu with a search box:

![Menu for choosing a trigger](images/flow-trigger-menu.png)

A few useful canvas features:
- **Undo/redo** (Ctrl+Z / Ctrl+Shift+Z) — if you accidentally move or delete something.
- **Duplicate block** — copies the settings without copying its connections, handy for similar
  variants.
- **Send test** — on email/SMS/WhatsApp blocks, you can fire off a real test message to yourself
  before running the campaign on real customers.

### Conditions you can set

For example: the customer has a specific tag, their total order value exceeds an amount, their
score is high enough, a number of days has (or hasn't) passed since their last order, they're in
the top N% by spend/order frequency, they're in (or not in) a given segment, or they've bought a
specific product/category. "Is in a counted segment" uses the list from the last count of the segment
instead of checking all of its conditions again. Conditions can be combined: "all must match" (AND) or "any one is
enough" (OR) — and you can even nest groups inside each other (e.g. "has tag VIP AND (score ≥ 999
OR spent ≥ $1000)").

![The condition menu in a campaign](images/flow-condition-menu.png)

### Actions a campaign can take

Add a tag, send an email (optionally at the best time for that specific customer — see below),
generate a coupon, show a popup on the site, add loyalty points, add product recommendations,
insert dynamic content into an email, generate content with a local AI model (Ollama — no
customer data ever leaves your store), send an SMS, send a persistent on-site notification, send
an NPS survey, send a WhatsApp message, send a push notification, split traffic into two variants
(A/B test), or call an external system via a webhook.

![The action menu](images/flow-action-menu.png)

### Sending at the customer's best time

On the "Send Email" action you can turn on optimal send-time delivery — the system checks what
hour this specific customer usually opens/clicks your emails (from their own history) and waits
to send until that hour, instead of sending right away. It needs a handful of that customer's own
past opens/clicks to work — if there isn't enough data yet, the email just goes out immediately,
same as before.

## Orders without an account (guests)

Campaigns that start when an order is placed, shipped, canceled or refunded can also run for guests.
This is off by default. Turn it on in **Stores → Configuration → Ordo Automation → Orders Placed
Without an Account**.

![The setting for campaigns on guest orders](images/guest-campaigns-config.png)

- It also applies to the campaigns you already have. Look through them first.
- Marketing email goes only to guests subscribed to the newsletter. Order updates go to everyone who
  has not unsubscribed.
- Every email has an unsubscribe link.
- Actions that need an account, such as tags and points, do nothing for a guest.

The condition **Order of a guest or a customer** limits a campaign to one of the two. Example: invite
only the people who bought without an account to create one.

![A campaign only for orders without an account](images/flow-guest-condition.png)

## Calendars

Two separate views: the **Campaign Action Timeline** shows relative delays (e.g. "60 minutes after
the trigger"), and the **Scheduled Campaign Calendar** is a real month-grid for campaigns that run
on a specific date or recurring schedule.

![Campaign Action Timeline](images/campaign-timeline.png)
