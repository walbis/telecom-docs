# Zaman Senkronizasyonu (GPS, PTP, SyncE)

## Özet

Mobil ağlarda hassas zaman senkronizasyonu kritik öneme sahiptir. LTE ve 5G ağları, TDD çalışması, handover koordinasyonu ve hücre interferans yönetimi için mikrosaniye hassasiyetinde senkronizasyon gerektirir.

---

## İlgili Terimler

[GPS](../01-GLOSSARY.md#g), [PTP](../01-GLOSSARY.md#p), [SyncE](../01-GLOSSARY.md#s), [GNSS](../01-GLOSSARY.md#g), [IEEE 1588](../01-GLOSSARY.md#i)

---

## Neden Senkronizasyon Gerekli?

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SENKRONİZASYON GEREKSİNİMLERİ                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   1. TDD (Time Division Duplex):                                           │
│   ──────────────────────────────                                           │
│   • DL ve UL aynı frekansı paylaşır                                        │
│   • Zaman dilimleri hassas olmalı                                          │
│   • Hücreler arası interferans önleme                                      │
│                                                                             │
│   Senkron TDD:                  Asenkron TDD (KÖTÜ):                       │
│   ┌────┬────┬────┬────┐        ┌────┬────┬────┬────┐                       │
│   │ DL │ UL │ DL │ UL │        │ DL │ UL │ DL │ UL │  Cell A               │
│   └────┴────┴────┴────┘        └────┴────┴────┴────┘                       │
│   ┌────┬────┬────┬────┐           ┌────┬────┬────┬────┐                    │
│   │ DL │ UL │ DL │ UL │           │ DL │ UL │ DL │ UL │  Cell B            │
│   └────┴────┴────┴────┘           └────┴────┴────┴────┘                    │
│   Hizalı → Girişim yok         Kayık → DL↔UL girişimi!                     │
│                                                                             │
│   2. Handover:                                                             │
│   ─────────────                                                            │
│   • Hücreler arası koordinasyon                                            │
│   • Kesintisiz geçiş                                                       │
│                                                                             │
│   3. MIMO ve CoMP:                                                         │
│   ─────────────────                                                        │
│   • Çoklu hücre koordinasyonu                                              │
│   • Faz senkronizasyonu                                                    │
│                                                                             │
│   4. 5G URLLC:                                                             │
│   ─────────────                                                            │
│   • <1 ms gecikme garantisi                                                │
│   • Hassas zamanlama kritik                                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Senkronizasyon Yöntemleri

### 1. GPS/GNSS

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         GPS/GNSS SENKRONİZASYON                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   GPS (Global Positioning System):                                         │
│   • ABD askeri uydu sistemi                                                │
│   • 31+ uydu, ~20,200 km yükseklik                                         │
│   • Zaman hassasiyeti: ~10 ns                                              │
│                                                                             │
│   GNSS (Global Navigation Satellite System):                               │
│   • GPS (ABD)                                                              │
│   • GLONASS (Rusya)                                                        │
│   • Galileo (Avrupa)                                                       │
│   • BeiDou (Çin)                                                           │
│                                                                             │
│   Baz İstasyonunda GPS Alıcısı:                                            │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                                                                     │  │
│   │     ┌─────────┐        GPS Antenna                                  │  │
│   │     │ ● ● ● ● │       ┌───────────┐                                │  │
│   │     │ ● ● ● ● │       │    ▲      │                                │  │
│   │     │ eNodeB  │───────│    │      │                                │  │
│   │     │         │       │  GPS Rx   │                                │  │
│   │     └─────────┘       └───────────┘                                │  │
│   │          │                 │                                        │  │
│   │          │    1PPS (1 Pulse Per Second)                             │  │
│   │          │◄────────────────┘                                        │  │
│   │          │                                                          │  │
│   │          │    10 MHz Reference                                      │  │
│   │          │◄────────────────┘                                        │  │
│   │                                                                     │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   1PPS: Her saniyede bir darbe (UTC ile senkron)                           │
│   10 MHz: Frekans referansı                                                │
│                                                                             │
│   Avantajlar:                                                              │
│   ✓ Çok hassas (~10 ns)                                                    │
│   ✓ Global kapsama                                                         │
│   ✓ Bağımsız (network gerekmez)                                            │
│                                                                             │
│   Dezavantajlar:                                                           │
│   ✗ Anten görüş açısı gerekli                                              │
│   ✗ İç mekanlarda zor                                                      │
│   ✗ Jamming/spoofing riski                                                 │
│   ✗ Ek donanım maliyeti                                                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2. PTP (Precision Time Protocol)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PTP (IEEE 1588)                                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   PTP: Ağ üzerinden hassas zaman senkronizasyonu                           │
│   IEEE 1588v2: <1 μs hassasiyet                                            │
│                                                                             │
│   Grandmaster Clock (GPS'e bağlı)                                          │
│          │                                                                 │
│          │ Ethernet/IP                                                     │
│          ▼                                                                 │
│   ┌─────────────────┐                                                      │
│   │   PTP Switch 1  │ Boundary Clock (BC)                                  │
│   └─────────────────┘                                                      │
│          │                                                                 │
│          ▼                                                                 │
│   ┌─────────────────┐                                                      │
│   │   PTP Switch 2  │ Boundary Clock (BC)                                  │
│   └─────────────────┘                                                      │
│          │                                                                 │
│          ▼                                                                 │
│   ┌─────────────────┐                                                      │
│   │   eNodeB/gNB    │ Slave Clock                                          │
│   └─────────────────┘                                                      │
│                                                                             │
│   PTP Mesaj Akışı:                                                         │
│   ─────────────────                                                        │
│   Master                                              Slave                │
│      │                                                   │                 │
│      │  Sync (t1)                                        │                 │
│      │ ────────────────────────────────────────────────►│                 │
│      │                                                   │ t2 kaydet       │
│      │  Follow_Up (t1 değeri)                            │                 │
│      │ ────────────────────────────────────────────────►│                 │
│      │                                                   │                 │
│      │                            Delay_Req (t3)         │                 │
│      │ ◄────────────────────────────────────────────────│                 │
│      │ t4 kaydet                                         │                 │
│      │                                                   │                 │
│      │  Delay_Resp (t4 değeri)                           │                 │
│      │ ────────────────────────────────────────────────►│                 │
│      │                                                   │                 │
│      │                                                   │ Offset = ((t2-t1)│
│      │                                                   │         -(t4-t3))/2
│      │                                                   │ Delay = ((t2-t1)│
│      │                                                   │        +(t4-t3))/2
│      ▼                                                   ▼                 │
│                                                                             │
│   Avantajlar:                                                              │
│   ✓ Mevcut IP/Ethernet altyapısını kullanır                                │
│   ✓ GPS'e alternatif                                                       │
│   ✓ İç mekanlarda çalışır                                                  │
│                                                                             │
│   Dezavantajlar:                                                           │
│   ✗ Ağ gecikmesi değişkenliği (PDV)                                        │
│   ✗ BC desteği gerekli (switch'lerde)                                      │
│   ✗ Son kaynak yine GPS                                                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3. SyncE (Synchronous Ethernet)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         SyncE                                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   SyncE: Ethernet üzerinden frekans senkronizasyonu                        │
│   ITU-T G.8261, G.8262, G.8264                                             │
│                                                                             │
│   Sadece FREKANS senkronizasyonu (zaman değil!)                            │
│                                                                             │
│   Primary Reference Clock (PRC)                                            │
│   (Cesium/GPS tabanlı)                                                     │
│          │                                                                 │
│          │ Ethernet PHY Layer                                              │
│          ▼ (Clock recovery)                                                │
│   ┌─────────────────┐                                                      │
│   │   SyncE Switch  │ SSU (Synchronization Supply Unit)                    │
│   └─────────────────┘                                                      │
│          │                                                                 │
│          │ Ethernet PHY Layer                                              │
│          ▼                                                                 │
│   ┌─────────────────┐                                                      │
│   │   SyncE Switch  │                                                      │
│   └─────────────────┘                                                      │
│          │                                                                 │
│          ▼                                                                 │
│   ┌─────────────────┐                                                      │
│   │   eNodeB/gNB    │                                                      │
│   └─────────────────┘                                                      │
│                                                                             │
│   Çalışma Prensibi:                                                        │
│   ─────────────────                                                        │
│   • Ethernet sinyalinden clock çıkarılır                                   │
│   • Her switch clock'u bir sonrakine aktarır                               │
│   • PDH/SDH gibi senkron teknolojilerin Ethernet versiyonu                 │
│                                                                             │
│   SyncE + PTP Kombinasyonu:                                                │
│   ─────────────────────────                                                │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                                                                     │  │
│   │   SyncE: Frekans senkronizasyonu (sürekli, stabil)                  │  │
│   │          └── Clock drift önleme                                     │  │
│   │                                                                     │  │
│   │   PTP:   Faz/Zaman senkronizasyonu (periyodik mesajlar)             │  │
│   │          └── ToD (Time of Day) bilgisi                              │  │
│   │                                                                     │  │
│   │   Birlikte: En iyi sonuç                                            │  │
│   │                                                                     │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Senkronizasyon Gereksinimleri

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SENKRONİZASYON GEREKSİNİMLERİ                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Teknoloji      │ Frekans      │ Faz/Zaman       │ Notlar                 │
│   ───────────────┼──────────────┼─────────────────┼────────────────────────│
│   LTE FDD        │ ±50 ppb      │ Gerekli değil   │ Sadece frekans         │
│   LTE TDD        │ ±50 ppb      │ ±1.5 μs         │ Faz kritik             │
│   LTE-A TDD      │ ±50 ppb      │ ±1.5 μs         │ CA için önemli         │
│   5G NR FR1      │ ±50 ppb      │ ±1.5 μs         │ TDD için               │
│   5G NR FR2      │ ±50 ppb      │ ±130 ns         │ mmWave çok hassas      │
│   5G URLLC       │ ±50 ppb      │ ±100 ns         │ Ultra-low latency      │
│                                                                             │
│   ppb = parts per billion (milyarda bir)                                   │
│                                                                             │
│   50 ppb örneği:                                                           │
│   1 GHz clock → 50 Hz sapma → 0.00005% hata                                │
│   1 gün sonra → ~4.3 ms kayma (tolere edilemez!)                           │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Holdover Gereksinimleri:                                                 │
│   ─────────────────────────                                                │
│   GPS/PTP kaybedildiğinde lokal osilatör ile devam etme süresi             │
│                                                                             │
│   │ Osilatör Tipi      │ Holdover Süresi  │ Maliyet       │                │
│   ├────────────────────┼──────────────────┼───────────────┤                │
│   │ TCXO               │ Dakikalar        │ Düşük         │                │
│   │ OCXO               │ Saatler          │ Orta          │                │
│   │ Rubidium           │ Günler           │ Yüksek        │                │
│   │ Cesium             │ Aylar            │ Çok yüksek    │                │
│                                                                             │
│   TCXO: Temperature Compensated Crystal Oscillator                         │
│   OCXO: Oven Controlled Crystal Oscillator                                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Senkronizasyon Hiyerarşisi

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SENKRONİZASYON HİYERARŞİSİ                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                         GPS Satellites                                     │
│                              │                                             │
│                              ▼                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                    PRC (Primary Reference Clock)                    │  │
│   │                    Stratum 1 (±1×10⁻¹¹)                             │  │
│   │                    Cesium atomic clock                              │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                              │                                             │
│                              ▼                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                    SSU (Synchronization Supply Unit)                │  │
│   │                    Stratum 2 (±1.6×10⁻⁸)                            │  │
│   │                    Rubidium/OCXO                                    │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                              │                                             │
│                              ▼                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                    SEC (SDH Equipment Clock)                        │  │
│   │                    Stratum 3 (±4.6×10⁻⁶)                            │  │
│   │                    Transport equipment                              │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                              │                                             │
│                              ▼                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                    eNodeB/gNB                                       │  │
│   │                    (±50 ppb = ±5×10⁻⁸)                              │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Yedekleme Stratejileri

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    YEDEKLEME STRATEJİLERİ                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Birincil: GPS                                                            │
│      │                                                                     │
│      │ Başarısız olursa                                                    │
│      ▼                                                                     │
│   İkincil: PTP (Packet network üzerinden)                                  │
│      │                                                                     │
│      │ Başarısız olursa                                                    │
│      ▼                                                                     │
│   Üçüncül: SyncE (Frekans)                                                 │
│      │                                                                     │
│      │ Başarısız olursa                                                    │
│      ▼                                                                     │
│   Holdover: Lokal osilatör                                                 │
│      │                                                                     │
│      │ Holdover süresi dolunca                                             │
│      ▼                                                                     │
│   Free-run: Senkronizasyon kaybı (alarm!)                                  │
│                                                                             │
│   Tipik Konfigürasyon:                                                     │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                                                                     │  │
│   │   ┌─────────────────┐                                               │  │
│   │   │     eNodeB      │                                               │  │
│   │   ├─────────────────┤                                               │  │
│   │   │ GPS Rx ─────────┼──► 1PPS + 10MHz (Birincil)                   │  │
│   │   │ PTP Client ─────┼──► Zaman (İkincil)                           │  │
│   │   │ SyncE ──────────┼──► Frekans (Üçüncül)                         │  │
│   │   │ OCXO ───────────┼──► Holdover                                  │  │
│   │   └─────────────────┘                                               │  │
│   │                                                                     │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Karşılaştırma Tablosu

| Özellik | GPS/GNSS | PTP | SyncE |
|---------|----------|-----|-------|
| **Senkronizasyon** | Frekans + Faz | Frekans + Faz | Sadece Frekans |
| **Hassasiyet** | ~10 ns | <1 μs | ±4.6 ppm |
| **Altyapı** | Anten + Rx | IP network | Ethernet PHY |
| **Bağımsızlık** | Yüksek | Orta | Düşük |
| **Maliyet** | Orta | Düşük | Düşük |
| **İç Mekan** | Zor | Kolay | Kolay |
| **Güvenlik** | Jamming riski | Spoofing riski | Güvenli |

---

## İlgili Dokümanlar

- [RAN Mimarisi](../02-ARCHITECTURE/04-ran.md) - Baz istasyonu yapısı
- [PHY Katmanı](../03-PROTOCOL-STACK/02-phy-layer.md) - TDD timing
- [LTE vs 5G](../07-COMPARISON/01-lte-vs-5g.md) - Senkronizasyon farkları

---

## Referanslar

- ITU-T G.8261: Timing and synchronization
- ITU-T G.8262: SyncE timing characteristics
- IEEE 1588-2008: Precision Time Protocol
- 3GPP TS 36.104: LTE base station radio transmission

---

*Zaman senkronizasyonu, TDD ağlarının temel gereksinimidir. GPS, PTP ve SyncE kombinasyonu güvenilir çözüm sağlar.*
