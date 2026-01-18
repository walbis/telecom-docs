# Güç Kontrolü (Power Control)

## Özet

Güç kontrolü, mobil cihazların (UE) ve baz istasyonlarının iletim gücünü optimize eden mekanizmadır. Amaç, yeterli sinyal kalitesi sağlarken girişimi minimize etmek ve pil ömrünü uzatmaktır.

---

## İlgili Terimler

[TPC](../01-GLOSSARY.md#t), [Open Loop](../01-GLOSSARY.md#o), [Closed Loop](../01-GLOSSARY.md#c), [Path Loss](../01-GLOSSARY.md#p), [RSRP](../01-GLOSSARY.md#r), [PHR](../01-GLOSSARY.md#p)

---

## Neden Güç Kontrolü Gerekli?

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     GÜÇ KONTROLÜ GEREKSİNİMİ                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Problem 1: Near-Far Problemi                                             │
│   ─────────────────────────────                                            │
│                                                                             │
│        eNodeB                                                              │
│          │                                                                 │
│          │  UE1 (yakın, aynı güç)          UE2 (uzak, aynı güç)            │
│          │  ════════════════════►          ····················►           │
│          │  Çok güçlü sinyal               Çok zayıf sinyal               │
│          │                                                                 │
│          │  Sonuç: UE1'in sinyali UE2'nin sinyalini bastırır               │
│          │                                                                 │
│   Çözüm: UE1 gücünü azalt, UE2 gücünü artır                                │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Problem 2: Girişim (Interference)                                        │
│   ─────────────────────────────────                                        │
│                                                                             │
│        eNodeB A                     eNodeB B                               │
│          │                             │                                   │
│          │         UE                  │                                   │
│          │◄────────●────────────────►  │                                   │
│          │    Serving               Neighbor                               │
│          │                             │                                   │
│                                                                             │
│   UE maksimum güç kullanırsa → eNodeB B'ye girişim yapar                   │
│   Çözüm: Sadece gerekli kadar güç kullan                                   │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Problem 3: Pil Ömrü                                                      │
│   ────────────────────                                                     │
│                                                                             │
│   Güç Amplifikatörü: Telefonun en çok pil tüketen bileşeni                 │
│   Yüksek güç = Kısa pil ömrü                                               │
│                                                                             │
│   Çözüm: Minimum gerekli gücü kullan                                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Güç Kontrol Tipleri

### Open Loop vs Closed Loop

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    GÜÇ KONTROL TİPLERİ                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   OPEN LOOP (Açık Döngü):                                                  │
│   ───────────────────────                                                  │
│   • UE kendi başına güç hesaplar                                           │
│   • Downlink sinyalinden path loss tahmin eder                             │
│   • Hızlı ama yaklaşık                                                     │
│   • İlk erişim (RACH) için kullanılır                                      │
│                                                                             │
│   UE:                                                                      │
│   ┌─────────────────────────────────────────────────────────────────┐      │
│   │ 1. DL sinyalini ölç (RSRP)                                      │      │
│   │ 2. Path Loss = Tx Power (bilinir) - RSRP                        │      │
│   │ 3. Gerekli UL güç = Hedef + Path Loss + Düzeltme faktörleri     │      │
│   │ 4. Hesaplanan güçle ilet                                        │      │
│   └─────────────────────────────────────────────────────────────────┘      │
│                                                                             │
│   Varsayım: DL ve UL path loss benzer (genellikle doğru, FDD'de farklı     │
│             olabilir)                                                      │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   CLOSED LOOP (Kapalı Döngü):                                              │
│   ───────────────────────────                                              │
│   • eNodeB/gNB UE'ye güç komutları gönderir                                │
│   • Gerçek UL sinyale göre ayarlama                                        │
│   • Daha hassas ama gecikme var                                            │
│   • Normal veri iletimi için kullanılır                                    │
│                                                                             │
│   UE                                                   eNodeB/gNB          │
│    │                                                       │               │
│    │  UL Data (mevcut güçle)                               │               │
│    │ ─────────────────────────────────────────────────────►│               │
│    │                                                       │ ← Ölç         │
│    │                                                       │               │
│    │  TPC Komutu: +1 dB, 0 dB, -1 dB                       │               │
│    │ ◄─────────────────────────────────────────────────────│               │
│    │                                                       │               │
│    │  UL Data (ayarlanmış güçle)                           │               │
│    │ ─────────────────────────────────────────────────────►│               │
│    │                                                       │               │
│                                                                             │
│   TPC (Transmit Power Control) komutları:                                  │
│   • Genellikle her subframe (1 ms) gönderilir                              │
│   • Tipik değerler: -1, 0, +1, +3 dB                                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Uplink Güç Kontrolü Formülü

### LTE Uplink Power Control

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    LTE PUSCH GÜÇ KONTROLÜ                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   P_PUSCH = min(P_CMAX, 10log₁₀(M_PUSCH) + P_O_PUSCH + α×PL + Δ_TF + f)    │
│                                                                             │
│   Parametreler:                                                            │
│   ─────────────                                                            │
│   P_CMAX     = Maksimum UE gücü (tipik 23 dBm = 200 mW)                    │
│   M_PUSCH    = Atanan RB sayısı (bant genişliği)                           │
│   P_O_PUSCH  = Hedef alınan güç (hücre veya UE spesifik)                   │
│   α (alfa)   = Fractional path loss faktörü (0.4 - 1.0)                    │
│   PL         = Path Loss = Ref_Power - RSRP                                │
│   Δ_TF       = Transport Format düzeltmesi (MCS'e bağlı)                   │
│   f          = Closed-loop düzeltmesi (TPC komutları)                      │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Örnek Hesaplama:                                                         │
│   ────────────────                                                         │
│   Verilen:                                                                 │
│   • RSRP = -95 dBm                                                         │
│   • eNodeB Tx Power = 43 dBm (20 W)                                        │
│   • P_O_PUSCH = -90 dBm                                                    │
│   • α = 0.8                                                                │
│   • M_PUSCH = 10 RB                                                        │
│   • Δ_TF = 0, f = 0 (başlangıç)                                            │
│                                                                             │
│   Hesaplama:                                                               │
│   PL = 43 - (-95) = 138 dB                                                 │
│   P_PUSCH = 10log₁₀(10) + (-90) + 0.8×138 + 0 + 0                          │
│           = 10 - 90 + 110.4                                                │
│           = 30.4 dBm                                                       │
│                                                                             │
│   Sonuç: min(23, 30.4) = 23 dBm (maksimum güç sınırlaması)                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Fractional Power Control

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FRACTIONAL POWER CONTROL                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   α (alfa) parametresi: Path loss'un ne kadarının telafi edileceği         │
│                                                                             │
│   α = 1.0 (Tam Telafi):                                                    │
│   • Tüm path loss telafi edilir                                            │
│   • Tüm UE'ler eNodeB'de aynı güçte alınır                                 │
│   • Hücre kenarındaki UE max güç kullanır                                  │
│   • Komşu hücreye girişim yüksek                                           │
│                                                                             │
│   α = 0.5 (Kısmi Telafi):                                                  │
│   • Path loss'un yarısı telafi edilir                                      │
│   • Yakın UE: Düşük güç, yüksek SINR, yüksek MCS                           │
│   • Uzak UE: Orta güç, düşük SINR, düşük MCS                               │
│   • Toplam throughput optimal                                              │
│                                                                             │
│   α = 0 (Telafi Yok):                                                      │
│   • Sabit iletim gücü (path loss'a bakılmaz)                               │
│   • Pratik değil, kullanılmaz                                              │
│                                                                             │
│   Grafiksel:                                                               │
│                                                                             │
│   Güç ▲                                                                    │
│   (dBm)│                                                                   │
│    23 ─┼─────────────────────────────────── α=1.0                          │
│        │                        ╱                                          │
│        │                   ╱                                               │
│        │              ╱         α=0.5                                      │
│        │         ╱                                                         │
│     0 ─┼────────────────────────────────────────────────────               │
│        └────────────────────────────────────────────────────► Path Loss    │
│         Yakın                                          Uzak                │
│                                                                             │
│   Tipik değer: α = 0.8 (iyi denge)                                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## TPC Komutları

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         TPC KOMUTLARI                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   TPC (Transmit Power Control) değerleri:                                  │
│                                                                             │
│   │ TPC │ Accumulation Mode │ Absolute Mode │                              │
│   ├─────┼───────────────────┼───────────────┤                              │
│   │  0  │      -1 dB        │    -4 dB      │                              │
│   │  1  │       0 dB        │    -1 dB      │                              │
│   │  2  │      +1 dB        │    +1 dB      │                              │
│   │  3  │      +3 dB        │    +4 dB      │                              │
│                                                                             │
│   Accumulation Mode:                                                       │
│   ─────────────────                                                        │
│   • TPC komutları birikir (accumulate)                                     │
│   • f(i) = f(i-1) + δ_PUSCH                                                │
│   • Küçük adımlarla ince ayar                                              │
│   • Varsayılan mod                                                         │
│                                                                             │
│   Absolute Mode:                                                           │
│   ───────────────                                                          │
│   • Her komut mutlak değer                                                 │
│   • f(i) = δ_PUSCH                                                         │
│   • Büyük adımlarla hızlı ayar                                             │
│   • Nadir kullanılır                                                       │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Örnek TPC Akışı (Accumulation):                                          │
│                                                                             │
│   Subframe │ TPC │ δ    │ f(i)  │ Açıklama                                 │
│   ─────────┼─────┼──────┼───────┼──────────────────────────────            │
│      0     │  -  │  -   │   0   │ Başlangıç                                │
│      1     │  2  │ +1   │  +1   │ Sinyal zayıf, güç artır                  │
│      2     │  2  │ +1   │  +2   │ Hala zayıf                               │
│      3     │  1  │  0   │  +2   │ Şimdi iyi                                │
│      4     │  1  │  0   │  +2   │ Sabit tut                                │
│      5     │  0  │ -1   │  +1   │ Biraz fazla, azalt                       │
│      6     │  1  │  0   │  +1   │ Optimal                                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Power Headroom Report (PHR)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    POWER HEADROOM REPORT (PHR)                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   PHR = P_CMAX - P_PUSCH                                                   │
│                                                                             │
│   UE'nin ne kadar güç "rezervi" kaldığını bildirir                         │
│                                                                             │
│   Örnek:                                                                   │
│   P_CMAX = 23 dBm (max güç)                                                │
│   P_PUSCH = 15 dBm (şu anki güç)                                           │
│   PHR = 23 - 15 = 8 dB                                                     │
│                                                                             │
│   Anlamı: UE 8 dB daha güç artırabilir                                     │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   PHR Değerleri ve Anlamları:                                              │
│                                                                             │
│   PHR > 0:  UE'nin rezerv gücü var                                         │
│             • eNodeB daha fazla RB atayabilir                              │
│             • Daha yüksek MCS kullanılabilir                               │
│                                                                             │
│   PHR ≈ 0:  UE maksimum güçte                                              │
│             • Daha fazla kaynak verilse bile veri hızı artmaz              │
│             • eNodeB scheduling'de dikkatli olmalı                         │
│                                                                             │
│   PHR < 0:  UE yetersiz güçte (power limited)                              │
│             • Hedef SINR sağlanamıyor                                      │
│             • Daha az RB atanmalı veya daha düşük MCS                      │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   PHR Trigger'ları:                                                        │
│   • Periyodik (10-500 ms aralıklarla)                                      │
│   • Path loss değiştiğinde (eşik aşılınca)                                 │
│   • P_CMAX değiştiğinde                                                    │
│   • Timer süre dolunca                                                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Downlink Güç Kontrolü

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    DOWNLINK GÜÇ KONTROLÜ                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   DL'de güç kontrolü UL kadar dinamik değildir                             │
│                                                                             │
│   eNodeB genellikle:                                                       │
│   • Toplam gücünü sabit tutar                                              │
│   • Güç, RB'ler arasında dağıtılır                                         │
│   • Power Boosting belirli kanallar için yapılabilir                       │
│                                                                             │
│   Power Allocation Parametreleri:                                          │
│   ───────────────────────────────                                          │
│                                                                             │
│   ρ_A (rho_A): PDSCH RE gücü / Reference Signal (RS) gücü                  │
│   ρ_B (rho_B): Belirli OFDM sembolleri için güç oranı                      │
│                                                                             │
│   Tipik Konfigürasyon:                                                     │
│                                                                             │
│   Güç ▲                                                                    │
│       │   ┌───┐   ┌───┐   ┌───┐   ┌───┐   ┌───┐                           │
│       │   │RS │   │   │   │RS │   │   │   │RS │                           │
│       │───┤   ├───┤   ├───┤   ├───┤   ├───┤   ├───                        │
│       │   │   │   │   │   │   │   │   │   │   │                           │
│       │   │   │   │   │   │   │   │   │   │   │                           │
│       └───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───► Frekans               │
│                                                                             │
│   RS (Reference Signal): Kanal ölçümü için sabit güç                       │
│   PDSCH: Veri için güç, ρ_A ile ayarlanır                                  │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   5G NR'de Beamforming ile DL Güç Kontrolü:                                │
│   ───────────────────────────────────────────                              │
│                                                                             │
│   • Her beam ayrı güç ayarına sahip olabilir                               │
│   • Kullanıcıya özel güç ayarlaması mümkün                                 │
│   • Beam sweeping sırasında güç optimize edilir                            │
│                                                                             │
│          gNB                                                               │
│          ┌────────────────┐                                                │
│          │ ●●●●●●●●●●●●●● │                                                │
│          └────────────────┘                                                │
│             /│        │\                                                   │
│            / │        │ \  Farklı güç seviyeleri                           │
│           /  │        │  \                                                 │
│          ▼   ▼        ▼   ▼                                                │
│        [UE1] [UE2]  [UE3] [UE4]                                            │
│        Yakın  Uzak   Yakın  Uzak                                           │
│        P=low P=high P=low P=high                                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## UE Güç Sınıfları

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        UE GÜÇ SINIFLARI                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   LTE UE Power Classes:                                                    │
│                                                                             │
│   │ Sınıf │ Max Güç   │ mW       │ Tipik Cihaz         │                   │
│   ├───────┼───────────┼──────────┼─────────────────────┤                   │
│   │   1   │ 31 dBm    │ 1260 mW  │ Araç modemi         │                   │
│   │   2   │ 26 dBm    │ 400 mW   │ Tablet              │                   │
│   │   3   │ 23 dBm    │ 200 mW   │ Akıllı telefon ✓    │                   │
│   │   4   │ 21 dBm    │ 125 mW   │ Bazı telefonlar     │                   │
│   │   5   │ 20 dBm    │ 100 mW   │ IoT cihazlar        │                   │
│                                                                             │
│   Not: Class 3 (23 dBm) en yaygın kullanılan sınıftır                      │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   5G NR Power Classes (FR1 - Sub-6 GHz):                                   │
│                                                                             │
│   │ Sınıf │ Max Güç   │ mW       │ Notlar              │                   │
│   ├───────┼───────────┼──────────┼─────────────────────┤                   │
│   │   1   │ 31 dBm    │ 1260 mW  │ FWA, CPE            │                   │
│   │   2   │ 26 dBm    │ 400 mW   │ Laptop, tablet      │                   │
│   │   3   │ 23 dBm    │ 200 mW   │ Akıllı telefon ✓    │                   │
│                                                                             │
│   5G NR Power Classes (FR2 - mmWave):                                      │
│                                                                             │
│   │ Sınıf │ Max EIRP  │ Notlar                        │                    │
│   ├───────┼───────────┼───────────────────────────────┤                    │
│   │   1   │ 43 dBm    │ FWA terminali                 │                    │
│   │   2   │ 35 dBm    │ Handheld (üst seviye)         │                    │
│   │   3   │ 23 dBm    │ Handheld (standart) ✓         │                    │
│   │   4   │ 18 dBm    │ Compact handheld              │                    │
│                                                                             │
│   EIRP = Effective Isotropic Radiated Power                                │
│          (anten kazancı dahil)                                             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Güç Kontrol Senaryosu

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    GERÇEK HAYAT SENARYOSU                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Kullanıcı trende seyahat ediyor:                                         │
│                                                                             │
│   Durum 1: İstasyonda (yakın)                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │ • RSRP: -75 dBm (mükemmel)                                          │  │
│   │ • Path Loss: 43 - (-75) = 118 dB                                    │  │
│   │ • Hesaplanan P_PUSCH: 10 dBm                                        │  │
│   │ • PHR: 23 - 10 = 13 dB (bol rezerv)                                 │  │
│   │ • MCS: Yüksek (64-QAM), hız: 50 Mbps                                │  │
│   │ • Pil tüketimi: Düşük                                               │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                          │                                                 │
│                          ▼ Tren hareket etti                               │
│                                                                             │
│   Durum 2: Tren hızlanıyor (orta mesafe)                                   │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │ • RSRP: -95 dBm (orta)                                              │  │
│   │ • Path Loss: 138 dB                                                 │  │
│   │ • Hesaplanan P_PUSCH: 20 dBm                                        │  │
│   │ • PHR: 23 - 20 = 3 dB (az rezerv)                                   │  │
│   │ • MCS: Orta (16-QAM), hız: 20 Mbps                                  │  │
│   │ • TPC: +1, +1, 0, 0, +1... (güç artırılıyor)                        │  │
│   │ • Pil tüketimi: Orta                                                │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                          │                                                 │
│                          ▼ Hücre kenarına yaklaşıyor                       │
│                                                                             │
│   Durum 3: Hücre kenarı (uzak)                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │ • RSRP: -115 dBm (zayıf)                                            │  │
│   │ • Path Loss: 158 dB                                                 │  │
│   │ • Hesaplanan P_PUSCH: 35 dBm (limit aşıyor!)                        │  │
│   │ • Gerçek güç: 23 dBm (maksimum)                                     │  │
│   │ • PHR: 0 veya negatif (power limited)                               │  │
│   │ • MCS: Düşük (QPSK), hız: 2 Mbps                                    │  │
│   │ • Scheduler: Daha az RB atıyor                                      │  │
│   │ • Pil tüketimi: Yüksek                                              │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                          │                                                 │
│                          ▼ Handover başlıyor                               │
│                                                                             │
│   Durum 4: Yeni hücreye handover                                           │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │ • Yeni hücre RSRP: -85 dBm                                          │  │
│   │ • Open loop ile başlangıç gücü hesaplanır                           │  │
│   │ • Closed loop ile ince ayar başlar                                  │  │
│   │ • Güç düşer, MCS artar, hız artar                                   │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## LTE vs 5G Güç Kontrolü

| Özellik | LTE | 5G NR |
|---------|-----|-------|
| **Open Loop** | Var | Var (gelişmiş) |
| **Closed Loop** | Var | Var (daha hızlı) |
| **TPC Komut Hızı** | 1 ms | Mini-slot (0.125 ms+) |
| **PHR** | Periyodik | Event-triggered |
| **Beam-based PC** | Yok | Var |
| **Max UE Power** | 23 dBm (Class 3) | 23 dBm (Class 3) |
| **Fractional PC** | Basit | Gelişmiş (per beam) |

---

## İlgili Dokümanlar

- [Modülasyon](01-modulation.md) - AMC ile ilişki
- [Hücre Seçimi](03-cell-selection.md) - Path loss, RSRP
- [MAC Katmanı](../03-PROTOCOL-STACK/03-mac-layer.md) - PHR, TPC
- [Hata Düzeltme](04-error-correction.md) - Güç ve hata ilişkisi

---

## Referanslar

- 3GPP TS 36.213: E-UTRA Physical layer procedures (Power Control)
- 3GPP TS 38.213: NR Physical layer procedures

---

*Güç kontrolü, spektral verimlilik, girişim yönetimi ve pil ömrü arasında denge kuran kritik bir mekanizmadır.*
