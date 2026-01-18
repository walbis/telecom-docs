# Kablosuz vs Kablolu Ağlar

## Özet

Kablosuz (LTE/5G) ve kablolu (Ethernet/Fiber) ağlar farklı kullanım senaryolarına uygundur. Her birinin avantaj ve dezavantajları vardır.

---

## Temel Karşılaştırma

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    KABLOSUZ vs KABLOLU                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   │ Özellik        │ Kablosuz (LTE/5G)  │ Kablolu (Ethernet/Fiber) │       │
│   ├────────────────┼────────────────────┼──────────────────────────┤       │
│   │ Ortam          │ Hava (RF)          │ Bakır/Cam fiber          │       │
│   │ Mobilite       │ Tam                │ Yok                      │       │
│   │ Kurulum        │ Kolay              │ Altyapı gerekli          │       │
│   │ Hız            │ 1-20 Gbps          │ 1-400 Gbps               │       │
│   │ Gecikme        │ 1-30 ms            │ <1 ms                    │       │
│   │ Güvenilirlik   │ Değişken           │ Çok yüksek               │       │
│   │ Girişim        │ Var (RF)           │ Minimal                  │       │
│   │ Güvenlik       │ Şifreleme gerekli  │ Fiziksel izolasyon       │       │
│   │ Maliyet        │ Spektrum lisansı   │ Altyapı yatırımı         │       │
│   │ Ölçeklenebilir │ Hücre ekleme       │ Port/Switch ekleme       │       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Protokol Stack Karşılaştırması

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PROTOKOL STACK KARŞILAŞTIRMASI                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Kablosuz (LTE/5G):              Kablolu (Ethernet):                      │
│                                                                             │
│   ┌─────────────────────┐         ┌─────────────────────┐                  │
│   │        IP           │         │        IP           │                  │
│   ├─────────────────────┤         ├─────────────────────┤                  │
│   │   SDAP (5G only)    │         │                     │                  │
│   ├─────────────────────┤         │                     │                  │
│   │       PDCP          │         │                     │                  │
│   │  (Şifreleme, ROHC)  │         │                     │                  │
│   ├─────────────────────┤         ├─────────────────────┤                  │
│   │        RLC          │         │                     │                  │
│   │   (Segmentasyon)    │         │                     │                  │
│   ├─────────────────────┤         ├─────────────────────┤                  │
│   │        MAC          │         │     Ethernet MAC    │                  │
│   │  (HARQ, Scheduling) │         │    (CSMA/CD, FD)    │                  │
│   ├─────────────────────┤         ├─────────────────────┤                  │
│   │        PHY          │         │   Ethernet PHY      │                  │
│   │  (OFDM, Modülasyon) │         │  (PAM, Encoding)    │                  │
│   └─────────────────────┘         └─────────────────────┘                  │
│                                                                             │
│   Kablosuz:                       Kablolu:                                 │
│   • Daha fazla katman             • Basit stack                            │
│   • Hata düzeltme kritik          • Ortam güvenilir                        │
│   • Scheduling merkezi            • Best-effort veya QoS                   │
│   • Şifreleme zorunlu             • Opsiyonel (802.1X)                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Hata Düzeltme Mekanizmaları

| Katman | Kablosuz (LTE/5G) | Kablolu (Ethernet) |
|--------|-------------------|-------------------|
| **PHY** | FEC (Turbo/LDPC/Polar) | FEC (yok veya temel) |
| **MAC** | HARQ (soft combining) | Yok |
| **Link** | RLC ARQ | Yok (üst katman) |
| **Transport** | TCP (gerekirse) | TCP (gerekirse) |

---

## Kullanım Senaryoları

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    KULLANIM SENARYOLARI                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Kablosuz Tercih:                                                         │
│   ─────────────────                                                        │
│   • Mobilite gerekli (telefon, tablet, araç)                               │
│   • Kablolama zor/mümkün değil                                             │
│   • Hızlı kurulum                                                          │
│   • Geçici bağlantılar                                                     │
│   • Geniş alan kapsama                                                     │
│   • IoT/sensör ağları (bazıları)                                           │
│                                                                             │
│   Kablolu Tercih:                                                          │
│   ─────────────────                                                        │
│   • Sabit lokasyon (ofis, ev, data center)                                 │
│   • Maksimum hız ve güvenilirlik                                           │
│   • Düşük gecikme kritik (finans, HFT)                                     │
│   • Yüksek güvenlik (fiziksel izolasyon)                                   │
│   • Backhaul/backbone ağları                                               │
│   • Video prodüksiyon                                                      │
│                                                                             │
│   Hibrit:                                                                  │
│   ────────                                                                 │
│   • Mobil fronthaul (5G RAN)                                               │
│   • SD-WAN (kablosuz yedekleme)                                            │
│   • Fixed Wireless Access (FWA)                                            │
│   • Enterprise WiFi + Cellular                                             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## İlgili Dokümanlar

- [LTE vs 5G](01-lte-vs-5g.md) - Kablosuz teknoloji karşılaştırması
- [Ethernet, Fiber, GPON](03-ethernet-fiber-gpon.md) - Kablolu teknolojiler

---

*Her teknolojinin kendi avantajları vardır. Hibrit çözümler genellikle en iyi sonucu verir.*
