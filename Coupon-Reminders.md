[Polski](#polski) | [English](#english)

# Polski

# Przypomnienia o kuponach

Kampania może dać klientowi kupon ważny przez kilka dni. Zanim kupon wygaśnie, Ordo może o nim
przypomnieć, jeśli klient jeszcze go nie użył.

## Jak to ustawić

1. W kampanii, która daje kupon, dodaj akcję **Generate Coupon** i wypełnij pole **Valid for (days)**.
   Kupon bez terminu nie dostanie przypomnienia.
2. Utwórz drugą kampanię z wyzwalaczem **Coupon Expiring Soon** i wiadomością: e-mailem, SMS-em albo
   inną. Bez takiej kampanii nic nie wyjdzie.

![Kampania z przypomnieniem o kuponie](images/coupon-expiring-campaign.png)

We własnym szablonie e-maila możesz pokazać kod i datę: `{{var coupon_code}}` i
`{{var coupon_expires_at}}`.

## Kiedy wychodzi przypomnienie

**Sklepy → Konfiguracja → Ordo Automation → Engagement & Retention → Coupon Expiry**

![Ustawienie przypomnień o kuponach](images/coupon-expiry-config.png)

Domyślnie 3 dni przed końcem ważności. 0 wyłącza przypomnienia.

Kupon ważny krócej niż ten czas dostaje przypomnienie w połowie swojej ważności. Przykład: o kuponie na
2 dni Ordo przypomni po jednym dniu.

Każdy kupon dostaje najwyżej jedno przypomnienie.

---

# English

# Coupon Reminders

A campaign can give a customer a coupon that is valid for a few days. Before it runs out, Ordo can remind
the customer about it, if it hasn't been used yet.

## How to set it up

1. In the campaign that gives the coupon, add the **Generate Coupon** action and fill in **Valid for
   (days)**. A coupon with no end date gets no reminder.
2. Create a second campaign with the **Coupon Expiring Soon** trigger and a message: an email, an SMS or
   another one. Without such a campaign nothing is sent.

![A campaign that reminds about a coupon](images/coupon-expiring-campaign.png)

In your own email template you can show the code and the date: `{{var coupon_code}}` and
`{{var coupon_expires_at}}`.

## When the reminder goes out

**Stores → Configuration → Ordo Automation → Engagement & Retention → Coupon Expiry**

![The setting for coupon reminders](images/coupon-expiry-config.png)

By default 3 days before the coupon runs out. 0 turns reminders off.

A coupon valid for a shorter time gets its reminder halfway through. Example: for a 2-day coupon, Ordo
reminds after one day.

Each coupon gets one reminder at most.
