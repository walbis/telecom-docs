# RLC Katmanı (Radio Link Control)

## Özet

RLC katmanı, MAC ve PDCP katmanları arasında yer alır. Ana görevleri segmentasyon (büyük paketleri parçalama), reassembly (parçaları birleştirme) ve ARQ ile hata kontrolüdür.

---

## İlgili Terimler

[RLC](../01-GLOSSARY.md#r), [ARQ](../01-GLOSSARY.md#a), [PDU](../01-GLOSSARY.md#p), [SDU](../01-GLOSSARY.md#s), [AM](../01-GLOSSARY.md#a), [UM](../01-GLOSSARY.md#u), [TM](../01-GLOSSARY.md#t)

---

## RLC Katmanının Görevleri

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        RLC KATMANI GÖREVLERİ                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   1. Segmentation (Bölümleme)                                              │
│      └── Büyük PDCP PDU'ları MAC'ın kabul edeceği boyuta bölme             │
│                                                                             │
│   2. Reassembly (Birleştirme)                                              │
│      └── Segmentleri alıcıda birleştirme                                   │
│                                                                             │
│   3. ARQ (Automatic Repeat Request)                                        │
│      └── Kayıp PDU'lar için yeniden iletim (sadece AM modunda)             │
│                                                                             │
│   4. Reordering (Yeniden Sıralama)                                         │
│      └── Sıra dışı gelen PDU'ları düzenleme                                │
│                                                                             │
│   5. Duplicate Detection (Kopya Tespiti)                                   │
│      └── Aynı PDU'nun tekrar alınmasını engelleme                          │
│                                                                             │
│   6. RLC SDU Discard                                                       │
│      └── Süresi dolan paketleri atma                                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## RLC Modları

### Üç Mod

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           RLC MODLARI                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                 TM (Transparent Mode)                               │  │
│   ├─────────────────────────────────────────────────────────────────────┤  │
│   │ • En basit mod - header yok                                         │  │
│   │ • Segmentasyon ve ARQ yok                                          │  │
│   │ • Veri olduğu gibi geçer                                           │  │
│   │ • Kullanım: BCCH, PCCH (broadcast, paging)                         │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                 UM (Unacknowledged Mode)                            │  │
│   ├─────────────────────────────────────────────────────────────────────┤  │
│   │ • Segmentasyon var, ARQ yok                                        │  │
│   │ • Hızlı ama güvenilirlik garantisi yok                             │  │
│   │ • Kayıp segment → SDU atılır                                       │  │
│   │ • Kullanım: VoIP, video streaming (gecikme kritik)                 │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                 AM (Acknowledged Mode)                              │  │
│   ├─────────────────────────────────────────────────────────────────────┤  │
│   │ • Segmentasyon + ARQ var                                           │  │
│   │ • Güvenilir iletim garantisi                                       │  │
│   │ • Kayıp segment → yeniden iletim                                   │  │
│   │ • Kullanım: Web browsing, dosya transferi, signaling               │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Mod Karşılaştırması

| Özellik | TM | UM | AM |
|---------|----|----|-----|
| **Header** | Yok | Var | Var |
| **Segmentasyon** | Yok | Var | Var |
| **Reordering** | Yok | Var | Var |
| **ARQ** | Yok | Yok | Var |
| **Duplicate Detection** | Yok | Yok | Var |
| **Gecikme** | En düşük | Düşük | Yüksek |
| **Güvenilirlik** | Yok | Orta | Yüksek |

---

## Segmentasyon ve Reassembly

### Segmentasyon İşlemi

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        SEGMENTASYON İŞLEMİ                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   PDCP'den gelen SDU (büyük paket):                                        │
│   ┌────────────────────────────────────────────────────────────────────┐   │
│   │                        RLC SDU (1500 byte)                         │   │
│   └────────────────────────────────────────────────────────────────────┘   │
│                                     │                                      │
│                                     ▼                                      │
│              MAC'ın kabul edeceği boyuta bölme                             │
│              (Transport Block Size'a göre)                                 │
│                                     │                                      │
│           ┌─────────────────────────┼─────────────────────────┐            │
│           ▼                         ▼                         ▼            │
│   ┌──────────────┐         ┌──────────────┐         ┌──────────────┐       │
│   │   RLC PDU    │         │   RLC PDU    │         │   RLC PDU    │       │
│   │  Segment 1   │         │  Segment 2   │         │  Segment 3   │       │
│   │  (500 byte)  │         │  (500 byte)  │         │  (500 byte)  │       │
│   └──────────────┘         └──────────────┘         └──────────────┘       │
│   │◄── SI=01 ──►│          │◄── SI=11 ──►│          │◄── SI=10 ──►│        │
│   (First seg.)             (Middle seg.)            (Last seg.)            │
│                                                                             │
│   SI (Segmentation Info) in LTE:                                           │
│   00 = Tam SDU (segmentasyon yok)                                          │
│   01 = İlk segment                                                         │
│   11 = Orta segment                                                        │
│   10 = Son segment                                                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 5G NR'de Segment Offset

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    5G NR SEGMENT OFFSET (SO)                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Orijinal SDU:                                                            │
│   ┌────────────────────────────────────────────────────────────────────┐   │
│   │ byte 0                                              byte 1499      │   │
│   └────────────────────────────────────────────────────────────────────┘   │
│           │                    │                    │                      │
│   SO=0    │        SO=500      │      SO=1000       │                      │
│   ▼       ▼                    ▼                    ▼                      │
│   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                 │
│   │ Segment 1    │    │ Segment 2    │    │ Segment 3    │                 │
│   │ SO=0         │    │ SO=500       │    │ SO=1000      │                 │
│   │ 0-499        │    │ 500-999      │    │ 1000-1499    │                 │
│   └──────────────┘    └──────────────┘    └──────────────┘                 │
│                                                                             │
│   5G NR'de SO (Segment Offset):                                            │
│   • İlk segment: SO yok (0 olarak varsayılır)                              │
│   • Sonraki segmentler: SO ile başlangıç pozisyonu belirtilir              │
│   • Avantaj: Kısmi retransmission mümkün                                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## RLC PDU Formatı

### LTE RLC AM PDU

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      LTE RLC AM PDU FORMATI                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │ D/C │ RF  │  P  │ FI  │  E  │      SN (10 bit)      │    Data      │  │
│   │ 1b  │ 1b  │ 1b  │ 2b  │ 1b  │         10b           │              │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   D/C = Data/Control (1=data, 0=control)                                   │
│   RF  = Re-segmentation Flag (re-segment edildi mi)                        │
│   P   = Polling bit (STATUS raporu iste)                                   │
│   FI  = Framing Info (SDU sınırları)                                       │
│   E   = Extension (daha fazla LI alanı var mı)                             │
│   SN  = Sequence Number (sıra numarası)                                    │
│                                                                             │
│   FI Değerleri:                                                            │
│   00 = İlk ve son byte SDU sınırında                                       │
│   01 = İlk byte SDU sınırında, son değil                                   │
│   10 = İlk byte SDU sınırında değil, son sınırda                           │
│   11 = Hiçbir byte SDU sınırında değil                                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 5G NR RLC AM PDU

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     5G NR RLC AM PDU FORMATI                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   12-bit SN versiyonu:                                                     │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │ D/C │  P  │ SI  │        SN (12 bit)        │ SO (16b) │  Data   │    │
│   │ 1b  │ 1b  │ 2b  │           12b             │ opsiyonel│         │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│   18-bit SN versiyonu:                                                     │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │ D/C │  P  │ SI  │ R  │        SN (18 bit)        │ SO │  Data   │     │
│   │ 1b  │ 1b  │ 2b  │ 2b │           18b             │16b │         │     │
│   └───────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│   SI (Segmentation Info):                                                  │
│   00 = Tam RLC SDU                                                         │
│   01 = İlk segment                                                         │
│   10 = Son segment                                                         │
│   11 = Orta segment                                                        │
│                                                                             │
│   5G NR'de 18-bit SN:                                                      │
│   • Daha büyük pencere = daha fazla out-of-order tolerance                 │
│   • Yüksek hızda gerekli (Gbps seviyeleri)                                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## ARQ Mekanizması (AM Modunda)

### ARQ İşleyişi

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           ARQ MEKANİZMASI                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Transmitter                                         Receiver              │
│       │                                                   │                 │
│       │  PDU SN=0                                         │                 │
│       │ ─────────────────────────────────────────────────►│                 │
│       │                                                   │ ✓ SN=0 alındı   │
│       │  PDU SN=1                                         │                 │
│       │ ─────────────────────────────────────────────────►│                 │
│       │                                                   │ ✓ SN=1 alındı   │
│       │  PDU SN=2                    ╳                    │                 │
│       │ ──────────────────────────── X (kayıp)            │                 │
│       │                                                   │ SN=2 yok!       │
│       │  PDU SN=3                                         │                 │
│       │ ─────────────────────────────────────────────────►│                 │
│       │                                                   │ SN=3 alındı     │
│       │                                                   │ SN=2 hala yok   │
│       │  PDU SN=4 (P=1, polling)                          │                 │
│       │ ─────────────────────────────────────────────────►│                 │
│       │                                                   │                 │
│       │                   STATUS PDU                      │                 │
│       │ ◄─────────────────────────────────────────────────│                 │
│       │   (ACK=5, NACK=2)                                 │                 │
│       │                                                   │                 │
│       │  Retx: PDU SN=2                                   │                 │
│       │ ─────────────────────────────────────────────────►│                 │
│       │                                                   │ ✓ SN=2 alındı   │
│       │                                                   │ → SDU yukarı    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### STATUS PDU

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         STATUS PDU FORMATI                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌──────────────────────────────────────────────────────────────────┐     │
│   │ D/C=0 │ CPT │   ACK_SN   │  E1  │ NACK_SN │ E1 │ E2 │ NACK_SN │ │     │
│   │       │ 3b  │   10/12b   │  1b  │  10/12b │ 1b │ 1b │  ...    │ │     │
│   └──────────────────────────────────────────────────────────────────┘     │
│                                                                             │
│   D/C = 0 (Control PDU)                                                    │
│   CPT = Control PDU Type (000 = STATUS)                                    │
│   ACK_SN = Bu SN'ye kadar tümü alındı                                      │
│   NACK_SN = Bu SN alınmadı, yeniden gönder                                 │
│   E1 = Daha fazla NACK var mı                                              │
│   E2 = Segment offset bilgisi var mı (kısmi NACK)                          │
│                                                                             │
│   Örnek:                                                                   │
│   ACK_SN = 10, NACK_SN = 3, NACK_SN = 7                                    │
│   → SN 0,1,2,4,5,6,8,9 alındı                                              │
│   → SN 3 ve 7 kayıp, yeniden gönderilmeli                                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Reordering (Yeniden Sıralama)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        REORDERING MEKANİZMASI                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Gelen PDU'lar:  SN=0, SN=1, SN=3, SN=2, SN=5, SN=4                       │
│                                                                             │
│   Reordering Buffer:                                                       │
│                                                                             │
│   t=1: SN=0 geldi → Hemen yukarı teslim                                    │
│        Buffer: [boş]                                                       │
│                                                                             │
│   t=2: SN=1 geldi → Hemen yukarı teslim                                    │
│        Buffer: [boş]                                                       │
│                                                                             │
│   t=3: SN=3 geldi → SN=2 bekleniyor, buffer'a al                           │
│        Buffer: [SN=3]                                                      │
│        t-Reordering timer başlat                                           │
│                                                                             │
│   t=4: SN=2 geldi → Beklenen geldi!                                        │
│        Buffer: [SN=2, SN=3] → Sıralı teslim et                             │
│        t-Reordering timer durdur                                           │
│                                                                             │
│   t=5: SN=5 geldi → SN=4 bekleniyor, buffer'a al                           │
│        Buffer: [SN=5]                                                      │
│        t-Reordering timer başlat                                           │
│                                                                             │
│   t=6: SN=4 geldi → Sıralı teslim                                          │
│        Buffer: [SN=4, SN=5] → Teslim                                       │
│                                                                             │
│   t-Reordering Timer:                                                      │
│   Timer süresi dolursa → Eksik PDU için NACK gönder veya at                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## RLC Penceresi

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          RLC PENCERE YÖNETİMİ                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Transmit Window:                                                         │
│                                                                             │
│      VT(A)              VT(S)                   VT(MS)                     │
│       │                   │                       │                        │
│       ▼                   ▼                       ▼                        │
│   ┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐               │
│   │ 0 │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │ 8 │ 9 │ A │ B │ C │ D │               │
│   └───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘               │
│   │◄──────────────────────►│◄──────────────────────────────►│              │
│       İletildi, ACK          Henüz iletilmedi                              │
│       bekleniyor             (transmit window)                             │
│                                                                             │
│   VT(A) = Acknowledge state variable (en düşük unACK'd SN)                 │
│   VT(S) = Send state variable (sonraki gönderilecek SN)                    │
│   VT(MS) = Maximum send (pencere sınırı)                                   │
│                                                                             │
│   Pencere Boyutu:                                                          │
│   LTE: 512 (10-bit SN için)                                                │
│   5G NR: 2048 (12-bit) veya 131072 (18-bit)                                │
│                                                                             │
│   Pencere dolduğunda → Yeni PDU gönderilemez                               │
│   ACK geldiğinde → VT(A) kayar, pencere açılır                             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## HARQ vs ARQ

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          HARQ vs ARQ KARŞILAŞTIRMASI                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Katman              │ MAC (HARQ)              │ RLC (ARQ)                 │
│   ────────────────────┼─────────────────────────┼───────────────────────────│
│   Çalışma Seviyesi    │ Transport Block         │ RLC PDU/Segment           │
│   Gecikme             │ ~8 ms (LTE)             │ ~40-100 ms                │
│   Deneme Sayısı       │ 4-8 deneme              │ Konfigüre edilebilir      │
│   Soft Combining      │ Var                     │ Yok                       │
│   Feedback            │ 1 bit (ACK/NACK)        │ STATUS PDU                │
│   Kapsam              │ Tek TTI                 │ Multiple PDU'lar          │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   İşleyiş Sırası:                                                          │
│                                                                             │
│   1. MAC HARQ başarısız olursa (max retransmission)                        │
│                         │                                                  │
│                         ▼                                                  │
│   2. RLC'ye bildirim: "Bu PDU iletilemedi"                                 │
│                         │                                                  │
│                         ▼                                                  │
│   3. RLC ARQ (AM modunda): STATUS bekler, NACK gelirse retransmit          │
│                         │                                                  │
│                         ▼                                                  │
│   4. RLC ARQ de başarısız olursa → PDCP'ye bildirim / discard              │
│                                                                             │
│   Not: İki katmanlı hata düzeltme sistemi güvenilirliği artırır            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## RLC SDU Discard

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          RLC SDU DISCARD                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   PDCP'den discard timer ile SDU gelir                                     │
│                                                                             │
│   PDCP                                                                     │
│     │                                                                      │
│     │ SDU + discardTimer=100ms                                             │
│     ▼                                                                      │
│   RLC                                                                      │
│     │                                                                      │
│     │ Segmentasyon                                                         │
│     │ ├── Segment 1 ─────► İletildi ─────► ACK                             │
│     │ ├── Segment 2 ─────► İletildi ─────► NACK (kayıp)                    │
│     │ │                    ...                                             │
│     │ │               100ms geçti!                                         │
│     │ │               discardTimer doldu                                   │
│     │ └── DISCARD ─────► SDU atıldı, retransmission iptal                  │
│     │                                                                      │
│     ▼                                                                      │
│   Alıcı tarafta:                                                           │
│   • Segment 1 alındı, Segment 2 bekleniyor                                 │
│   • t-Reordering timer dolar                                               │
│   • Tamamlanamayan SDU atılır                                              │
│                                                                             │
│   Amaç: Eski paketler için kaynak harcamayı önlemek                        │
│   Kullanım: Gerçek zamanlı trafik (VoIP), video streaming                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## LTE vs 5G NR RLC Karşılaştırması

| Özellik | LTE | 5G NR |
|---------|-----|-------|
| **SN Boyutu (AM)** | 10 bit (512 pencere) | 12/18 bit (2K/131K pencere) |
| **SN Boyutu (UM)** | 5 bit | 6/12 bit |
| **Segment Offset** | Length Indicator | SO alanı (daha verimli) |
| **Re-segmentation** | Var | Var (geliştirilmiş) |
| **Concatenation** | RLC'de | MAC'e taşındı |
| **Max SDU Size** | 8188 byte | 9000 byte |
| **Polling** | P bit | P bit (aynı) |
| **Out-of-Order** | t-Reordering | t-Reassembly (geliştirilmiş) |

### 5G NR'de Concatenation'ın MAC'e Taşınması

```
LTE'de (RLC'de concatenation):
┌──────────────────────────────────────────────────────────────────┐
│ RLC Header │ LI │ SDU 1 │ LI │ SDU 2 │ LI │ SDU 3 │             │
└──────────────────────────────────────────────────────────────────┘
  ↓
  RLC PDU
  ↓
┌──────────────────────────────────────────────────────────────────┐
│ MAC Header │                    RLC PDU                          │
└──────────────────────────────────────────────────────────────────┘

5G NR'de (MAC'te concatenation):
┌──────────────────────────────────────────────────────────────────┐
│ RLC Header │ SDU 1 │
└──────────────────────────────────────────────────────────────────┘
┌──────────────────────────────────────────────────────────────────┐
│ RLC Header │ SDU 2 │
└──────────────────────────────────────────────────────────────────┘
  ↓
  Ayrı RLC PDU'lar
  ↓
┌──────────────────────────────────────────────────────────────────┐
│ MAC Subhdr │ RLC PDU 1 │ MAC Subhdr │ RLC PDU 2 │ ...           │
└──────────────────────────────────────────────────────────────────┘

Avantaj: Düşük gecikme (PDU hemen gönderilebilir)
```

---

## İlgili Dokümanlar

- [MAC Katmanı](03-mac-layer.md) - Alt katman
- [PDCP Katmanı](05-pdcp-layer.md) - Üst katman
- [Hata Düzeltme](../04-RADIO/04-error-correction.md) - ARQ detayları
- [Stack Genel Bakış](01-stack-overview.md) - Tüm katmanlar

---

## Referanslar

- 3GPP TS 36.322: E-UTRA RLC protocol (LTE)
- 3GPP TS 38.322: NR RLC protocol (5G)
- 3GPP TS 36.323/38.323: PDCP specification

---

*RLC katmanı, büyük paketlerin radyo arayüzü üzerinden güvenilir iletimini sağlar. Segmentasyon ve ARQ mekanizmaları ile hem verimliliği hem güvenilirliği artırır.*
