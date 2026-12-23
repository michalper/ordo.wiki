[Polski](#polski) | [English](#english)

# Polski

# Gratisy przy przekroczeniu progu koszyka

Klasyczna promocja "wydaj X, dostań gratis" — w pełni automatyczna, bez kuponów do wpisywania.
Przykład: wydaj 100 zł i dostań gratis A, wydaj 200 zł i dostań gratis A oraz B. Gratis pojawia
się w koszyku automatycznie, w cenie 0 zł, gdy tylko suma koszyka przekroczy próg.

![Siatka ofert gratisów](images/free-gift-offers-grid.png)

## Jak to skonfigurować

W formularzu oferty ustawiasz:
- **Poziomy** — im wyższy próg wartości koszyka, tym więcej "slotów" na gratisy klient odblokowuje.
  Poziomy się sumują: przekroczenie wyższego progu nie zabiera gratisów z niższego, dolicza kolejne.
- **Pula produktów** — lista SKU, spośród których klient może wybrać, gdy się zakwalifikuje.

![Edycja oferty gratisu — poziomy kaskadowe](images/free-gift-offer-edit.png)

Przykład ze zrzutu: koszyk od 50 daje 1 gratis, od 100 dolicza 2 kolejne (razem 3), a od 200 jeszcze
3 (razem 6). Formularz sam pokazuje pod każdym progiem, ile gratisów wychodzi w sumie.

Jeśli klient usunie coś z koszyka i spadnie poniżej progu, gratis, do którego już się nie
kwalifikuje, jest automatycznie usuwany — nie trzeba pilnować tego ręcznie.

Włączasz to w **Sklepy → Konfiguracja → Ordo Automation → Free Gift Above Threshold**.

---

# English

# Free Gift Above Cart Threshold

The classic "spend $X, get a free gift" promotion — fully automatic, no coupon codes to type in.
Example: spend $100 and get gift A, spend $200 and get gift A and B. The gift is added to the cart
automatically, priced at $0, as soon as the cart total crosses the threshold.

![Free Gift Offers grid](images/free-gift-offers-grid.png)

## How to set it up

In the offer form you set:
- **Tiers** — the higher the cart-value threshold, the more gift "slots" a customer unlocks.
  Tiers stack: crossing a higher threshold doesn't remove the lower tier's gifts, it adds more.
- **Product pool** — the list of SKUs a customer can pick from once they qualify.

![Free gift offer edit — cascading tiers](images/free-gift-offer-edit.png)

Example from the screenshot: a cart from $50 gets 1 gift, from $100 another 2 (3 in total), and from
$200 another 3 (6 in total). The form shows the total under each tier.

If a customer removes something and the cart drops back below a threshold, a gift they no longer
qualify for is automatically removed — nothing to police manually.

Turn this on under **Stores → Configuration → Ordo Automation → Free Gift Above Threshold**.
