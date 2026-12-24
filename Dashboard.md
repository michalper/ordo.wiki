[Polski](#polski) | [English](#english)

# Polski

# Dashboard

To jest ekran startowy modułu — jedyna pozycja w menu admina o nazwie **Ordo Automation**.
Wszystkie pozostałe funkcje otwierasz z tego ekranu, klikając odpowiednią kartę.

![Dashboard](images/dashboard.png)

## Co widzisz na górze

Rząd kafelków ze statystykami: ile masz kampanii ogółem, ile jest aktywnych, ile cykli ponownych
zakupów śledzimy, ile masz aktywnych ofert gratisów, ile zamówień czeka na akceptację, ile zadań w
tle (cronów) zawiodło w ciągu ostatnich 24 godzin, ile jest ostatnio wykrytych alertów anomalii,
oraz średnia przewidywana wartość klienta (CLV) — kafelek z zawiedzionymi cronami warto sprawdzać
regularnie, bo pokazuje, czy wysyłki faktycznie działają.

## Karty nawigacyjne

Pogrupowane tak, żeby pasowały do tego, co faktycznie robisz jako marketer, a nie do struktury
technicznej:

- **Kampanie i automatyzacja** — budowanie kampanii, harmonogramy wysyłek, oferty gratisów.
- **Odbiorcy i targetowanie** — segmenty klientów (i ich pokrycie), Customer 360 (wszystko o
  jednym kliencie), reguły punktacji i przydziału leadów, oraz raporty: RFM, wydajność produktów,
  analityka przychodów (z atrybucją kuponu do kampanii), porównanie kampanii, retencja kohortowa
  (opcjonalnie zwężona do jednej kampanii pozyskującej) i lejek zakupowy/drop-off.
- **Kanały i treść** — bloki treści do maili, szablony WhatsApp, szkice szablonów e-mail
  (bezpieczna edycja przed opublikowaniem), synchronizacja segmentu jako grupy remarketingowej
  Google Ads/Meta, kondycja nadawcy e-maili (patrz [E-maile](Email-Delivery)), oraz testowa
  wysyłka przed uruchomieniem kampanii na żywo.
- **Zgodność i ustawienia** — RODO/zgody klientów, ogólna konfiguracja.
- **Diagnostyka** — widoki tylko do podglądu, przydatne gdy coś nie działa jak powinno: log
  wysłanych wiadomości, odebrane odpowiedzi SMS/WhatsApp i opt-outy, kolejka akceptacji zamówień,
  historia uruchomień i błędów zadań w tle, alerty anomalii, kondycja feedu produktowego, log
  audytowy zapisów kampanii/segmentów, oraz zarejestrowane subskrypcje Web Push i obserwacji cen.

Poniżej kart znajdziesz też listę Twoich ostatnich kampanii z szybkim linkiem do edycji każdej z
nich.

---

# English

# Dashboard

This is the module's home screen — the only entry in the admin menu called **Ordo Automation**.
Every other feature opens from here by clicking the matching card.

![Dashboard](images/dashboard.png)

## What you see at the top

A row of stat tiles: total campaigns, how many are enabled, how many reorder cycles are being
tracked, how many gift offers are active, how many orders are stuck waiting for approval, how
many background jobs failed in the last 24 hours, how many anomaly alerts were recently detected,
and the average projected customer lifetime value (CLV) — the failed-jobs tile is worth checking
regularly, since it tells you whether sends are actually going out.

## Navigation cards

Grouped the way you'd actually think about your work as a marketer, not by technical structure:

- **Campaigns & Automation** — building campaigns, scheduling sends, gift offers.
- **Audience & Targeting** — customer segments (and their overlap), Customer 360 (everything
  about one customer), scoring and lead-routing rules, and the reports: RFM, product performance,
  revenue analytics (with coupon-to-campaign attribution), campaign comparison, cohort retention
  (optionally narrowed to one acquisition campaign), and the purchase funnel/drop-off report.
- **Channels & Content** — email content blocks, WhatsApp templates, email template drafts (edit
  safely, then publish when ready), syncing a segment as a Google Ads/Meta remarketing audience,
  sender health (see [Emails](Email-Delivery)), and a test-send tool before you go live with a campaign.
- **Compliance & Settings** — customer GDPR/consent, general configuration.
- **Diagnostics** — read-only views useful when something isn't behaving as expected: every
  message sent, inbound SMS/WhatsApp replies and opt-outs, the order-approval queue, a history of
  background job runs and failures, anomaly alerts, product feed health, an admin audit trail of
  every campaign/segment save, and the registered Web Push and price-watch subscriptions.

Below the cards you'll also find a list of your recent campaigns with a quick link to edit each
one.
