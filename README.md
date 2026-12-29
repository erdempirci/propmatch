<div align="center">

# PropMatch

**Two-tab prop account tool: session risk and gold hedge calculator** · İki sekmeli prop hesabı aracı: seans riski ve altın hedge hesaplayıcı

[Live demo / Canlı](https://propmatch-zeta.vercel.app) · [English](#english) · [Türkçe](#türkçe)

</div>

---

## English

### About
PropMatch is a single-file web tool for prop firm traders with two tabs.

### Features
**Session Risk:** a Masaniello-based session risk calculator. It sets the session bankroll from the prop account's total loss limit and calculates how many dollars to risk on each trade and the matching lot size.

**Hedge (gold):** hedges a prop challenge with an opposite gold position on a real account. Enter the prop balance, the real balance and the prop lot; the tool returns the lot to open on the real account (in 0.01 steps).

Ratio: `h = (Fee + Cost allowance − Real P/L) ÷ (Prop balance − Breach level)`

If the prop account fails, the fee comes back; if it passes, the loss on the real account is the cost of the funded account. Defaults: prop 1 lot = $10 per $1 move, real 1 lot = $100 per $1 move (adjustable in settings).

### Tech stack
- Single file: `index.html` (static, no build step)
- Data is kept in the browser's `localStorage`

### Run locally
Open `index.html` in a browser.

### Disclaimer
Not financial advice. Some prop firms forbid external hedging in their rules; check before using.

---

## Türkçe

### Hakkında
PropMatch, prop firma işlemcileri için iki sekmeli, tek dosyalık bir web aracıdır.

### Özellikler
**Seans Risk:** Masaniello tabanlı seans risk hesaplayıcı. Prop hesabının toplam kayıp limitine göre seans kasasını belirler ve her işlemde kaç $ riske atılacağını, lot karşılığını hesaplar.

**Hedge (altın):** Prop challenge'ını gerçek hesapta ters yönde altın pozisyonuyla hedge eder. Prop bakiyesi, gerçek bakiye ve prop lotu girilir; gerçek hesapta açılacak lot (0,01 adımlı) çıkar.

Oran: `h = (Ücret + Masraf payı − Gerçek K/Z) ÷ (Prop bakiye − Patlama seviyesi)`

Prop patlarsa ücret geri gelir, geçerse gerçek hesaptaki kayıp fonlu hesabın maliyetidir. Varsayılan: prop 1 lot = 10$/1$ hareket, gerçek 1 lot = 100$/1$ hareket (ayarlardan değişir).

### Teknoloji
- Tek dosya: `index.html` (statik, build gerektirmez)
- Veriler tarayıcının `localStorage`'ında tutulur

### Yerelde çalıştırma
`index.html` dosyasını tarayıcıda açın.

### Uyarı
Finansal tavsiye değildir. Bazı prop firmaları dışarıdan hedge'i kurallarında yasaklar; kontrol edin.
