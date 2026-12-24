[Polski](#polski) | [English](#english)

# Polski

# Porzucone koszyki

Klient włożył produkty do koszyka i wyszedł. Po ustalonym czasie Ordo wysyła mu e-mail z listą
produktów i przyciskiem, który przywraca koszyk. Funkcja jest domyślnie wyłączona.

## Kto dostaje przypomnienie

- Klient z kontem, który nie wypisał się z promocyjnych e-maili.
- Gość, który zdążył podać adres e-mail.

Kto złożył zamówienie, nie dostaje przypomnienia.

## Ustawienia

**Sklepy → Konfiguracja → Ordo Automation → Engagement & Retention → Abandoned Cart Recovery**

![Ustawienia porzuconych koszyków](images/abandoned-cart-config.png)

| Ustawienie | Co robi | Domyślnie |
|---|---|---|
| Send reminder N minutes after last cart activity | ile czekać od ostatniej zmiany w koszyku | 120 |
| Minimum cart subtotal to trigger a reminder | pomija koszyki o niższej wartości | 0 |
| Maximum reminders per cart | ile przypomnień najwyżej; każde kolejne czeka tyle samo co pierwsze | 1 |
| Skip carts abandoned more than N days ago | nie pisze o starych koszykach, 0 = bez limitu | 30 |

Ordo sprawdza koszyki co 30 minut, więc e-mail może wyjść trochę później niż ustawiony czas.

## SMS albo WhatsApp, gdy e-maila nikt nie otworzył

Włącz **Cross-channel fallback**. Gdy klient nie otworzy e-maila przez 24 godziny (możesz to zmienić),
dostanie SMS albo WhatsApp. SMS jest w języku sklepu, podaje kwotę z walutą i link do koszyka.

Zanim to włączysz:

- **Włącz liczenie otwarć** — przez SendGrid albo [własne liczenie](Email-Delivery). Bez tego każdy
  e-mail wygląda na nieotwarty i wiadomość dostaną wszyscy.
- Klient musi mieć konto i wpisany numer **SMS Phone** oraz zgodę na ten kanał.
- WhatsApp wymaga zatwierdzonego szablonu.

## Własna kampania

Przypomnienie uruchamia też [kampanie](Campaigns) z wyzwalaczem "Cart Abandoned", na przykład żeby dodać
kupon albo tag. Działają tylko dla klientów z kontem. Klient, który doszedł do kasy i wyszedł, ma osobny
wyzwalacz i osobne ustawienia w sekcji **Checkout Abandonment**.

---

# English

# Abandoned Carts

A customer put products in the cart and left. After a set time Ordo sends an email with the list of
products and a button that brings the cart back. The feature is off by default.

## Who gets a reminder

- A customer with an account who has not opted out of promotional emails.
- A guest who got as far as entering an email address.

Nobody who placed the order gets a reminder.

## Settings

**Stores → Configuration → Ordo Automation → Engagement & Retention → Abandoned Cart Recovery**

![Abandoned cart settings](images/abandoned-cart-config.png)

| Setting | What it does | Default |
|---|---|---|
| Send reminder N minutes after last cart activity | how long to wait after the last change in the cart | 120 |
| Minimum cart subtotal to trigger a reminder | leaves out carts worth less | 0 |
| Maximum reminders per cart | the most reminders to send; each next one waits as long as the first | 1 |
| Skip carts abandoned more than N days ago | doesn't write about old carts, 0 = no limit | 30 |

Ordo checks carts every 30 minutes, so an email can go out a little later than the time you set.

## SMS or WhatsApp when nobody opened the email

Turn on **Cross-channel fallback**. When a customer doesn't open the email for 24 hours (you can change
it), they get an SMS or a WhatsApp message. The SMS is in the language of the shop and has the amount
with its currency and a link to the cart.

Before you turn it on:

- **Count email opens** — through SendGrid or with [Ordo's own counting](Email-Delivery). Without it
  every email looks unopened, and everybody gets the message.
- The customer needs an account, a number in **SMS Phone** and consent for that channel.
- WhatsApp needs an approved template.

## Your own campaign

The reminder also starts [campaigns](Campaigns) with the "Cart Abandoned" trigger, for example to add a
coupon or a tag. They run only for customers with an account. A customer who reached the checkout and left
has a separate trigger, with its own settings under **Checkout Abandonment**.
