[Polski](#polski) | [English](#english)

# Polski

# E-maile: zgody, dostarczanie i statystyki

Ta strona opisuje, kto dostaje promocyjne e-maile z Ordo, jak sprawdzić, czy trafiają do skrzynki
odbiorczej, i skąd biorą się liczby otwarć i kliknięć.

## Newsletter jako zgoda

Klient, który zapisze się do newslettera Magento, zgadza się też na promocyjne e-maile z Ordo.
Gdy się wypisze, te e-maile przestają przychodzić. Tak samo jest z gośćmi, którzy kupują bez konta,
jeśli włączysz [kampanie dla ich zamówień](Campaigns).

Klienci zapisani wcześniej nie są dopisywani sami. Zrobisz to jednym przyciskiem: **Ordo
Automation → GDPR / Consent**, karta **Newsletter subscribers**. Kto wcześniej zrezygnował z
wiadomości, pozostaje wypisany.

![Karta subskrybentów newslettera](images/newsletter-consent.png)

## Kondycja nadawcy

**Ordo Automation → Sender Health** pokazuje, czy Gmail i inne skrzynki mogą ufać Twoim e-mailom.
Kliknij **Check Now**. Sprawdzenie działa w tle.

![Sender Health](images/sender-health.png)

- **SPF** — wpis w domenie z listą serwerów, które mogą wysyłać w Twoim imieniu.
- **DMARC** — wpis, który mówi, co zrobić z podrobionymi e-mailami. Gmail i Yahoo wymagają go od
  sklepów, które wysyłają dużo.
- **Returned emails** — ile e-maili wróciło w ostatnich 30 dniach. Poniżej 2% jest w porządku.
  Ta liczba wymaga SendGrid, bo to on zgłasza zwroty.

Jeśli czegoś brakuje, treść wpisu dostaniesz od dostawcy poczty, a dodasz go w ustawieniach DNS
domeny. Trzeci wpis, DKIM, możesz sprawdzić tylko u dostawcy poczty.

## Adresy, które nie istnieją

Gdy SendGrid zgłosi, że adres nie istnieje, Ordo przestaje na niego pisać. Wysyłka wraca, gdy
klient zmieni adres. Ciągłe pisanie na martwe adresy psuje reputację nadawcy.

## Otwarcia i kliknięcia bez SendGrid

Sklep może sam policzyć, kto otworzył e-mail i w które linki kliknął. Ustawienie jest domyślnie
wyłączone.

- Linki w e-mailach prowadzą wtedy przez adres Twojego sklepu. Link do wypisania się pozostaje
  bez zmian.
- Dopisz to do swojej polityki prywatności.
- Otwarcia traktuj jako przybliżenie: część programów pocztowych sama wczytuje obrazki, a część
  je blokuje.
- Gdy ustawiony jest klucz SendGrid, liczy SendGrid, a to ustawienie nic nie robi.

## Konfiguracja

![Ustawienia e-mail](images/email-config.png)

**Sklepy → Konfiguracja → Ordo Automation → Messaging Channels → Email**:
- **Newsletter Sign-up Allows Promotional Emails** — newsletter jako zgoda, domyślnie włączone.
- **Count Opens and Clicks Without SendGrid** — własne liczenie, domyślnie wyłączone.
- **SendGrid Event Webhook Verification Key** — klucz, dzięki któremu SendGrid zgłasza
  dostarczenia, zwroty, otwarcia i kliknięcia.

---

# English

# Emails: consent, delivery and statistics

This page explains who gets promotional emails from Ordo, how to check whether they can reach the
inbox, and where the open and click numbers come from.

## Newsletter as consent

A customer who joins Magento's newsletter also agrees to promotional emails from Ordo. When they
leave it, these emails stop. The same goes for guests who
buy without an account, if you turn on [campaigns for their orders](Campaigns).

Customers who joined earlier are not added automatically. You can do it with one button: **Ordo
Automation → GDPR / Consent**, the **Newsletter subscribers** card. Anyone who opted out before
stays opted out.

![Newsletter subscribers card](images/newsletter-consent.png)

## Sender Health

**Ordo Automation → Sender Health** shows whether Gmail and other mailbox providers can trust your
emails. Click **Check Now**. The check runs in the background.

![Sender Health](images/sender-health.png)

- **SPF** — a record in your domain that lists the servers allowed to send in your name.
- **DMARC** — a record that says what to do with fake emails. Gmail and Yahoo require it from
  stores that send a lot.
- **Returned emails** — how many emails came back in the last 30 days. Below 2% is fine. This
  number needs SendGrid, which reports the returns.

If something is missing, your mail provider gives you the text of the record, and you add it in
your domain's DNS settings. The third record, DKIM, can only be checked at your mail provider.

## Addresses that do not exist

When SendGrid reports that an address does not exist, Ordo stops writing to it. Emails start again
when the customer changes the address. Writing to dead addresses again and again harms your
reputation as a sender.

## Opens and clicks without SendGrid

The store can count by itself who opened an email and which links they clicked. This is off by
default.

- Links in emails then lead through your store's address. The unsubscribe link stays as it is.
- Mention it in your privacy policy.
- Treat opens as an estimate: some mail programs load images on their own, others block them.
- When a SendGrid key is set, SendGrid does the counting and this setting does nothing.

## Configuration

![Email settings](images/email-config.png)

**Stores → Configuration → Ordo Automation → Messaging Channels → Email**:
- **Newsletter Sign-up Allows Promotional Emails** — newsletter as consent, on by default.
- **Count Opens and Clicks Without SendGrid** — the store's own counting, off by default.
- **SendGrid Event Webhook Verification Key** — the key that lets SendGrid report deliveries,
  returns, opens and clicks.
