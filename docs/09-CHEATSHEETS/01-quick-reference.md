# Hızlı Referans Kartı (Quick Reference)

Bu sayfa, telekomünikasyon konularına hızlı bakış için özet bilgiler içerir.

---

## Protokol Stack Özet

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        LTE/5G PROTOKOL STACK                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Katman   │ Kısaltma │ Görev                  │ LTE/5G Fark                │
│  ──────   │ ──────── │ ─────                  │ ──────────                 │
│  PHY      │ Physical │ Modülasyon, RF         │ 5G: LDPC, Polar, esnek SCS│
│  MAC      │ Medium   │ Scheduling, HARQ       │ 5G: 16 HARQ, mini-slot    │
│  RLC      │ Radio    │ Segmentasyon, ARQ      │ 5G: 18-bit SN             │
│  PDCP     │ Packet   │ Şifreleme, ROHC        │ 5G: Duplication           │
│  SDAP     │ Service  │ QoS Flow mapping       │ Sadece 5G                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Çekirdek Ağ Bileşenleri

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     LTE EPC → 5G Core Dönüşümü                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   LTE (EPC)          5G (5GC)           Görev                              │
│   ─────────          ────────           ─────                              │
│   MME          →     AMF + SMF          Mobilite + Session yönetimi        │
│   HSS          →     UDM + AUSF         Abone DB + Kimlik doğrulama        │
│   SGW + PGW    →     UPF                Veri yönlendirme                   │
│   PCRF         →     PCF                Politika kuralları                 │
│   -            →     NRF                Servis keşfi (yeni)                │
│   -            →     NSSF               Network slicing (yeni)             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Önemli Tanımlayıcılar

| ID | Uzunluk | Açıklama | Örnek |
|----|---------|----------|-------|
| **IMSI** | 15 hane | Abone kimliği | 286011234567890 |
| **IMEI** | 15 hane | Cihaz kimliği | 353456789012345 |
| **MSISDN** | Değişken | Telefon numarası | +905551234567 |
| **RNTI** | 16 bit | Geçici radyo ID | 0x1234 |
| **GUTI** | 80 bit | Geçici küresel ID | - |
| **QFI** | 6 bit | QoS Flow ID (5G) | 1-63 |
| **QCI** | 4 bit | QoS Class ID (LTE) | 1-9 |

---

## Arayüz Referansı

### LTE Arayüzleri
```
UE ◄──Uu──► eNodeB ◄──X2──► eNodeB
                │
         ┌──────┴──────┐
      S1-MME         S1-U
         │             │
        MME          SGW ◄──S5──► PGW ◄──SGi──► Internet
         │
        S6a
         │
        HSS
```

### 5G Arayüzleri
```
UE ◄──NR-Uu──► gNB ◄──Xn──► gNB
                 │
          ┌──────┴──────┐
         N2            N3
          │             │
         AMF          UPF ◄──N6──► DN (Internet)
          │             ▲
         N11           N4
          │             │
         SMF ──────────┘
```

---

## Modülasyon Seviyeleri

| Modülasyon | Bit/Sembol | Kullanım | SNR Gereksinimi |
|------------|------------|----------|-----------------|
| **QPSK** | 2 | Kötü sinyal | Düşük |
| **16-QAM** | 4 | Orta sinyal | Orta |
| **64-QAM** | 6 | İyi sinyal | Yüksek |
| **256-QAM** | 8 | Çok iyi sinyal | Çok yüksek |
| **1024-QAM** | 10 | Mükemmel (5G) | En yüksek |

---

## Hata Düzeltme Mekanizmaları

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        HATA DÜZELTME HİYERARŞİSİ                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Katman    Mekanizma       Gecikme     Açıklama                           │
│   ──────    ─────────       ───────     ────────                           │
│   PHY       FEC             0 ms        Turbo (LTE) / LDPC (5G)            │
│   MAC       HARQ            8 ms        Soft combining, max 4 deneme       │
│   RLC       ARQ             40-50 ms    AM modunda                         │
│   TCP       Retransmit      200 ms+     Son çare                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Frekans Bantları ve Menzil

| Frekans | Menzil | Kapasite | Kullanım |
|---------|--------|----------|----------|
| 700 MHz | 15-30 km | Düşük | Kırsal, iç mekan |
| 900 MHz | 10-20 km | Düşük-Orta | Geniş kapsama |
| 1800 MHz | 5-10 km | Orta | Şehir |
| 2100 MHz | 3-8 km | Orta-Yüksek | Şehir |
| 2600 MHz | 1-3 km | Yüksek | Yoğun alan |
| 3.5 GHz | 0.5-2 km | Çok yüksek | 5G sub-6 |
| 26-28 GHz | <500 m | Maksimum | 5G mmWave |

---

## Güç Seviyeleri

### UE (Telefon)
| Sınıf | Max Güç | mW | Kullanım |
|-------|---------|-----|----------|
| Class 3 | 23 dBm | 200 mW | Normal telefon |
| Class 2 | 26 dBm | 400 mW | Tablet |
| Class 1 | 31 dBm | 1260 mW | Araç modemi |

### eNodeB/gNB
| Tip | Güç | Menzil |
|-----|-----|--------|
| Macro | 10-40 W | 1-30 km |
| Micro | 2-5 W | 250-500 m |
| Pico | 100-500 mW | 50-100 m |
| Femto | 10-100 mW | 10-30 m |

---

## Sinyal Kalitesi Ölçümleri

| Ölçüm | Birim | İyi | Orta | Kötü |
|-------|-------|-----|------|------|
| **RSRP** | dBm | > -80 | -80 ile -100 | < -100 |
| **RSRQ** | dB | > -10 | -10 ile -15 | < -15 |
| **SINR** | dB | > 20 | 10-20 | < 10 |
| **CQI** | 0-15 | 12-15 | 7-11 | 0-6 |

---

## Zamanlama Parametreleri

### LTE
| Parametre | Değer |
|-----------|-------|
| Subframe | 1 ms |
| Slot | 0.5 ms |
| TTI | 1 ms |
| OFDM sembol | ~66.7 μs |
| Subcarrier spacing | 15 kHz |

### 5G NR
| Numerology (μ) | SCS | Slot Süresi | Kullanım |
|----------------|-----|-------------|----------|
| 0 | 15 kHz | 1 ms | LTE uyumu |
| 1 | 30 kHz | 0.5 ms | Sub-6 GHz |
| 2 | 60 kHz | 0.25 ms | Sub-6/mmWave |
| 3 | 120 kHz | 0.125 ms | mmWave |
| 4 | 240 kHz | 0.0625 ms | mmWave |

---

## 5G Kullanım Senaryoları

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           5G USE CASES                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Senaryo      │ Hız        │ Gecikme    │ Güvenilirlik │ Örnek            │
│   ───────      │ ───        │ ───────    │ ────────────  │ ─────            │
│   eMBB         │ 20 Gbps    │ ~10 ms     │ 99.9%        │ 4K/8K video      │
│   URLLC        │ ~Mbps      │ <1 ms      │ 99.9999%     │ Otonom araç      │
│   mMTC         │ ~kbps      │ ~1 s       │ 99%          │ IoT sensörler    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Şifreleme Algoritmaları

| Algoritma | Tip | LTE | 5G | Köken |
|-----------|-----|-----|-----|-------|
| **EEA0/NEA0** | Null | ✓ | ✓ | Test |
| **EEA1/NEA1** | SNOW3G | ✓ | ✓ | Avrupa |
| **EEA2/NEA2** | AES-CTR | ✓ | ✓ | ABD |
| **EEA3/NEA3** | ZUC | ✓ | ✓ | Çin |

---

## Hızlı Formüller

### Path Loss (Okumura-Hata)
```
L = 69.55 + 26.16×log(f) - 13.82×log(hb) + (44.9 - 6.55×log(hb))×log(d)

f = Frekans (MHz)
hb = Baz istasyonu yüksekliği (m)
d = Mesafe (km)
```

### Shannon Kapasitesi
```
C = B × log₂(1 + SNR)

C = Kapasite (bps)
B = Bant genişliği (Hz)
SNR = Sinyal/Gürültü oranı (lineer)
```

### SINR
```
SINR = Psignal / (Pinterference + Pnoise)

Tipik olarak dB cinsinden ifade edilir
```

---

## Sık Kullanılan Kısaltmalar

| Kısaltma | Tam Adı |
|----------|---------|
| UE | User Equipment |
| eNB/gNB | eNodeB / gNodeB |
| MME | Mobility Management Entity |
| HSS | Home Subscriber Server |
| SGW | Serving Gateway |
| PGW | PDN Gateway |
| AMF | Access and Mobility Function |
| SMF | Session Management Function |
| UPF | User Plane Function |
| HARQ | Hybrid ARQ |
| OFDM | Orthogonal Frequency Division Multiplexing |
| QoS | Quality of Service |
| RRC | Radio Resource Control |
| NAS | Non-Access Stratum |

---

## Yararlı Linkler

- [Sözlük (Glossary)](../01-GLOSSARY.md) - Tüm terimler
- [LTE Mimarisi](../02-ARCHITECTURE/01-lte-overview.md) - LTE genel bakış
- [5G Mimarisi](../02-ARCHITECTURE/02-5g-overview.md) - 5G genel bakış
- [Protokol Stack](../03-PROTOCOL-STACK/01-stack-overview.md) - Katmanlar
- [LTE vs 5G](../07-COMPARISON/01-lte-vs-5g.md) - Karşılaştırma

---

*Bu referans kartı, temel telekomünikasyon bilgilerine hızlı erişim için tasarlanmıştır.*
