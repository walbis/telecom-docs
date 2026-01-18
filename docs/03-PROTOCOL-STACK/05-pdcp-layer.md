# PDCP Katmanı (Packet Data Convergence Protocol)

## Özet

PDCP katmanı, RLC ve IP katmanları arasında yer alır. Ana görevleri şifreleme (ciphering), bütünlük koruması (integrity protection), başlık sıkıştırma (ROHC) ve handover sırasında veri kaybını önlemektir.

---

## İlgili Terimler

[PDCP](../01-GLOSSARY.md#p), [ROHC](../01-GLOSSARY.md#r), [Ciphering](../01-GLOSSARY.md#c), [Integrity Protection](../01-GLOSSARY.md#i), [HFN](../01-GLOSSARY.md#h), [COUNT](../01-GLOSSARY.md#c)

---

## PDCP Katmanının Görevleri

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       PDCP KATMANI GÖREVLERİ                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   User Plane (DRB)                      Control Plane (SRB)                │
│   ───────────────                       ─────────────────                  │
│   ┌─────────────────────┐               ┌─────────────────────┐            │
│   │ 1. Header Compression│              │ 1. Ciphering        │            │
│   │    (ROHC)            │              │                     │            │
│   │                      │              │ 2. Integrity        │            │
│   │ 2. Ciphering         │              │    Protection       │            │
│   │                      │              │                     │            │
│   │ 3. Sequence Number   │              │ 3. Sequence Number  │            │
│   │    Management        │              │    Management       │            │
│   │                      │              │                     │            │
│   │ 4. Duplicate         │              │ 4. Duplicate        │            │
│   │    Detection         │              │    Detection        │            │
│   │                      │              │                     │            │
│   │ 5. Reordering        │              └─────────────────────┘            │
│   │                      │                                                 │
│   │ 6. Handover Desteği  │                                                 │
│   │    (Duplication, DC) │                                                 │
│   └─────────────────────┘                                                  │
│                                                                             │
│   Not: Integrity protection LTE'de sadece SRB için,                        │
│        5G'de hem SRB hem DRB için uygulanabilir                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Başlık Sıkıştırma (ROHC)

### ROHC Nedir?

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                  ROHC (Robust Header Compression)                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Problem: IP/UDP/RTP başlıkları çok büyük                                 │
│                                                                             │
│   VoIP Paketi (Sıkıştırma olmadan):                                        │
│   ┌──────┬──────┬──────┬──────────────────────┐                            │
│   │ IP   │ UDP  │ RTP  │    Ses Verisi        │                            │
│   │ 20B  │  8B  │ 12B  │      20-30 B         │                            │
│   └──────┴──────┴──────┴──────────────────────┘                            │
│   │◄────── 40B ────────►│◄───── 20-30B ───────►│                           │
│                                                                             │
│   Başlık/Veri oranı = 40/20 = %200 overhead!                               │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ROHC ile:                                                                │
│   ┌───┬──────────────────────┐                                             │
│   │ 1-│    Ses Verisi        │                                             │
│   │ 4B│      20-30 B         │                                             │
│   └───┴──────────────────────┘                                             │
│                                                                             │
│   40 byte başlık → 1-4 byte'a düşer                                        │
│   %90+ sıkıştırma oranı                                                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### ROHC Profilleri

| Profil | ID | Desteklenen Protokoller |
|--------|-----|-------------------------|
| **Uncompressed** | 0x0000 | Tümü (sıkıştırma yok) |
| **RTP/UDP/IP** | 0x0001 | VoIP, video streaming |
| **UDP/IP** | 0x0002 | DNS, bazı oyunlar |
| **ESP/IP** | 0x0003 | IPSec VPN |
| **IP only** | 0x0004 | Genel IP trafiği |
| **RTP/UDP/IP (LLA)** | 0x0101 | Düşük gecikme RTP |
| **TCP/IP** | 0x0006 | Web, e-mail |

### ROHC Çalışma Modları

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        ROHC COMPRESSION STATES                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌──────────────────┐     Başarılı     ┌──────────────────┐               │
│   │ Initialization   │ ───────────────► │ First Order (FO) │               │
│   │ and Refresh (IR) │                  │                  │               │
│   └──────────────────┘                  └──────────────────┘               │
│           ▲                                      │                         │
│           │                                      │ Başarılı                │
│           │ Hata/Timeout                         ▼                         │
│           │                             ┌──────────────────┐               │
│           └──────────────────────────── │ Second Order (SO)│               │
│                                         │ (Minimum Header) │               │
│                                         └──────────────────┘               │
│                                                                             │
│   IR State:  Tam başlık gönderilir (40 byte)                               │
│   FO State:  Değişen alanlar + context ID (5-10 byte)                      │
│   SO State:  Sadece sequence bilgisi (1-4 byte)                            │
│                                                                             │
│   Hata olursa: SO → FO → IR (daha fazla bilgi gönderilir)                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Şifreleme (Ciphering)

### Şifreleme Akışı

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          PDCP ŞİFRELEME                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Düz Metin (Plaintext)                                                    │
│        │                                                                   │
│        ▼                                                                   │
│   ┌──────────────────────────────────────────────────────────────────┐     │
│   │                     ENCRYPTION ENGINE                            │     │
│   │  ┌─────────────────────────────────────────────────────────┐    │     │
│   │  │         128-bit Şifreleme Anahtarı (KUPenc/KRRCenc)     │    │     │
│   │  └─────────────────────────────────────────────────────────┘    │     │
│   │                              │                                  │     │
│   │  ┌─────────────────────────────────────────────────────────┐    │     │
│   │  │    COUNT (32-bit)  │  BEARER  │  DIRECTION  │           │    │     │
│   │  │    = HFN || SN     │   5-bit  │    1-bit    │           │    │     │
│   │  └─────────────────────────────────────────────────────────┘    │     │
│   │                              │                                  │     │
│   │                              ▼                                  │     │
│   │  ┌─────────────────────────────────────────────────────────┐    │     │
│   │  │              CIPHER ALGORITHM                           │    │     │
│   │  │         (EEA0/EEA1/EEA2/EEA3)                          │    │     │
│   │  │         (NEA0/NEA1/NEA2/NEA3 - 5G)                     │    │     │
│   │  └─────────────────────────────────────────────────────────┘    │     │
│   │                              │                                  │     │
│   │                              ▼                                  │     │
│   │                        KEYSTREAM                                │     │
│   └──────────────────────────────────────────────────────────────────┘     │
│                              │                                             │
│                              ▼                                             │
│                    ┌──────────────────┐                                    │
│   Plaintext ─────► │      XOR         │ ─────► Ciphertext                  │
│                    └──────────────────┘                                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### COUNT Yapısı

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           COUNT DEĞERİ                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   LTE:                                                                     │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │        HFN (20 bit)         │         PDCP SN (12 bit)           │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│   │◄─────────────── 32 bit COUNT ─────────────────────────────────────►│   │
│                                                                             │
│   5G NR:                                                                   │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │        HFN (14 bit)         │         PDCP SN (18 bit)           │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│   veya                                                                     │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │        HFN (20 bit)         │         PDCP SN (12 bit)           │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│   HFN = Hyper Frame Number                                                 │
│   • SN wrap-around olduğunda artar                                         │
│   • Aynı anahtarla tekrar kullanım önlenir                                 │
│                                                                             │
│   Örnek:                                                                   │
│   SN: 0, 1, 2, ... 4095, 0 (wrap), 1, 2, ...                              │
│   HFN: 0, 0, 0, ... 0,    1,        1, 1, ...                              │
│   COUNT: Sürekli artar → Unique keystream                                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Bütünlük Koruması (Integrity Protection)

### Bütünlük Hesaplama

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      INTEGRITY PROTECTION                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Message (Plaintext or Ciphertext)                                        │
│        │                                                                   │
│        ▼                                                                   │
│   ┌──────────────────────────────────────────────────────────────────┐     │
│   │                     INTEGRITY ENGINE                             │     │
│   │  ┌─────────────────────────────────────────────────────────┐    │     │
│   │  │         128-bit Bütünlük Anahtarı (KUPint/KRRCint)      │    │     │
│   │  └─────────────────────────────────────────────────────────┘    │     │
│   │                              │                                  │     │
│   │  ┌─────────────────────────────────────────────────────────┐    │     │
│   │  │    COUNT  │  BEARER  │  DIRECTION  │  MESSAGE          │    │     │
│   │  └─────────────────────────────────────────────────────────┘    │     │
│   │                              │                                  │     │
│   │                              ▼                                  │     │
│   │  ┌─────────────────────────────────────────────────────────┐    │     │
│   │  │           INTEGRITY ALGORITHM                           │    │     │
│   │  │         (EIA0/EIA1/EIA2/EIA3)                          │    │     │
│   │  │         (NIA0/NIA1/NIA2/NIA3 - 5G)                     │    │     │
│   │  └─────────────────────────────────────────────────────────┘    │     │
│   └──────────────────────────────────────────────────────────────────┘     │
│                              │                                             │
│                              ▼                                             │
│                     MAC-I (32 bit)                                         │
│                                                                             │
│   Alıcı tarafta:                                                           │
│   • Aynı hesaplama yapılır                                                 │
│   • Hesaplanan MAC-I = Gelen MAC-I ise → Bütünlük doğrulandı              │
│   • Eşleşmezse → Paket atılır, güvenlik alarmı                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Şifreleme vs Bütünlük

| Özellik | Şifreleme (Ciphering) | Bütünlük (Integrity) |
|---------|----------------------|---------------------|
| **Amaç** | Gizlilik | Değiştirilmeme garantisi |
| **Çıktı** | Ciphertext | MAC-I (32 bit) |
| **LTE Kullanım** | SRB + DRB | Sadece SRB |
| **5G Kullanım** | SRB + DRB | SRB + DRB (opsiyonel) |
| **Algoritma** | EEA/NEA | EIA/NIA |

---

## PDCP PDU Formatı

### LTE PDCP Data PDU

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       LTE PDCP DATA PDU                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   User Plane (12-bit SN):                                                  │
│   ┌──────┬───────────────┬──────────────────────────────────────────────┐  │
│   │ D/C  │  Reserved     │              PDCP SN (12 bit)                │  │
│   │  1   │      3        │                   12                         │  │
│   ├──────┴───────────────┴──────────────────────────────────────────────┤  │
│   │                             Data                                    │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   User Plane (7-bit SN, SRB için):                                         │
│   ┌──────┬──────────────────────────────────────────────────────────────┐  │
│   │ D/C  │              PDCP SN (7 bit)                                 │  │
│   │  1   │                   7                                          │  │
│   ├──────┴──────────────────────────────────────────────────────────────┤  │
│   │                             Data                                    │  │
│   ├─────────────────────────────────────────────────────────────────────┤  │
│   │                      MAC-I (32 bit) - SRB için                      │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   D/C = Data/Control (1 = Data PDU)                                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 5G NR PDCP Data PDU

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       5G NR PDCP DATA PDU                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   12-bit SN versiyonu:                                                     │
│   ┌──────┬──────────────┬─────────────────────────────────────────────┐    │
│   │ D/C  │   Reserved   │            PDCP SN (12 bit)                 │    │
│   │  1   │      3       │                  12                         │    │
│   ├──────┴──────────────┴─────────────────────────────────────────────┤    │
│   │                           Data                                    │    │
│   ├───────────────────────────────────────────────────────────────────┤    │
│   │               MAC-I (32 bit) - opsiyonel (DRB için de)            │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│   18-bit SN versiyonu:                                                     │
│   ┌──────┬──────────────┬─────────────────────────────────────────────┐    │
│   │ D/C  │   Reserved   │            PDCP SN (18 bit)                 │    │
│   │  1   │      5       │                  18                         │    │
│   ├──────┴──────────────┴─────────────────────────────────────────────┤    │
│   │                           Data                                    │    │
│   ├───────────────────────────────────────────────────────────────────┤    │
│   │               MAC-I (32 bit) - opsiyonel                          │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│   5G'de DRB için de integrity protection desteklenir                       │
│   (Özellikle URLLC için önemli)                                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Handover Desteği

### Lossless Handover

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      HANDOVER'DA PDCP ROLÜ                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   UE                Source eNB              Target eNB                      │
│    │                    │                       │                          │
│    │   Data (SN=5)      │                       │                          │
│    │ ◄──────────────────│                       │                          │
│    │   Data (SN=6)      │                       │                          │
│    │ ◄──────────────────│                       │                          │
│    │                    │   Handover Prepare    │                          │
│    │                    │ ─────────────────────►│                          │
│    │                    │                       │                          │
│    │                    │   PDCP Status         │                          │
│    │                    │   + Buffered Data     │                          │
│    │                    │ ─────────────────────►│                          │
│    │                    │   (SN=5,6,7,8 iletildi│                          │
│    │                    │    SN=7,8 ACK yok)    │                          │
│    │                    │                       │                          │
│    │◄───────────────────│ Handover Command      │                          │
│    │                    │                       │                          │
│    │  ════════════════ HANDOVER ═══════════════│                          │
│    │                                            │                          │
│    │   PDCP Status (First UL)                   │                          │
│    │   (SN=6'ya kadar aldım, 7 bekliyorum)      │                          │
│    │ ──────────────────────────────────────────►│                          │
│    │                                            │                          │
│    │   Data (SN=7,8) - Retransmission           │                          │
│    │ ◄──────────────────────────────────────────│                          │
│    │                                            │                          │
│    │   Data (SN=9,10) - New data                │                          │
│    │ ◄──────────────────────────────────────────│                          │
│                                                                             │
│   Sonuç: Veri kaybı yok (Lossless handover)                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### PDCP Duplication (5G NR)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      PDCP DUPLICATION (5G NR)                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Amaç: URLLC için ultra-güvenilirlik                                      │
│                                                                             │
│                         PDCP                                               │
│                           │                                                │
│                     ┌─────┴─────┐                                          │
│                     │ Duplicate │                                          │
│                     └─────┬─────┘                                          │
│                   ┌───────┴───────┐                                        │
│                   ▼               ▼                                        │
│              ┌────────┐     ┌────────┐                                     │
│              │ RLC 1  │     │ RLC 2  │                                     │
│              └────────┘     └────────┘                                     │
│                   │               │                                        │
│                   ▼               ▼                                        │
│              ┌────────┐     ┌────────┐                                     │
│              │ MAC 1  │     │ MAC 2  │                                     │
│              └────────┘     └────────┘                                     │
│                   │               │                                        │
│                   ▼               ▼                                        │
│              ┌────────┐     ┌────────┐                                     │
│              │Carrier1│     │Carrier2│                                     │
│              │ (PCell)│     │ (SCell)│                                     │
│              └────────┘     └────────┘                                     │
│                   │               │                                        │
│                   └───────┬───────┘                                        │
│                           ▼                                                │
│                         gNB                                                │
│                           │                                                │
│                     ┌─────┴─────┐                                          │
│                     │  De-dup   │  ← Aynı PDCP SN varsa birini at          │
│                     └───────────┘                                          │
│                                                                             │
│   Konfigürasyon seçenekleri:                                               │
│   • CA Duplication: Aynı gNB, farklı carrier'lar                           │
│   • DC Duplication: Farklı gNB'ler (MN + SN)                               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## İşleme Sırası

### Transmitter (Gönderen) Tarafı

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                   PDCP TRANSMITTER İŞLEME SIRASI                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   IP Paketi (üst katmandan)                                                │
│        │                                                                   │
│        ▼                                                                   │
│   ┌─────────────────────┐                                                  │
│   │ 1. SN Atama         │  PDCP SN ata ve COUNT hesapla                    │
│   └─────────────────────┘                                                  │
│        │                                                                   │
│        ▼                                                                   │
│   ┌─────────────────────┐                                                  │
│   │ 2. Header Compress  │  ROHC uygula (sadece UP)                         │
│   └─────────────────────┘                                                  │
│        │                                                                   │
│        ▼                                                                   │
│   ┌─────────────────────┐                                                  │
│   │ 3. Integrity (opt.) │  MAC-I hesapla (SRB zorunlu, DRB opsiyonel)      │
│   └─────────────────────┘                                                  │
│        │                                                                   │
│        ▼                                                                   │
│   ┌─────────────────────┐                                                  │
│   │ 4. Ciphering        │  Şifrele                                         │
│   └─────────────────────┘                                                  │
│        │                                                                   │
│        ▼                                                                   │
│   ┌─────────────────────┐                                                  │
│   │ 5. PDCP Header Ekle │  D/C, SN                                         │
│   └─────────────────────┘                                                  │
│        │                                                                   │
│        ▼                                                                   │
│   RLC'ye teslim (PDCP PDU)                                                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Receiver (Alıcı) Tarafı

```
   RLC'den al (PDCP PDU)
        │
        ▼
   ┌─────────────────────┐
   │ 1. PDCP Header Çöz  │  D/C, SN oku
   └─────────────────────┘
        │
        ▼
   ┌─────────────────────┐
   │ 2. Deciphering      │  Şifre çöz
   └─────────────────────┘
        │
        ▼
   ┌─────────────────────┐
   │ 3. Integrity Check  │  MAC-I doğrula (başarısızsa at)
   └─────────────────────┘
        │
        ▼
   ┌─────────────────────┐
   │ 4. Decompression    │  ROHC decompress (sadece UP)
   └─────────────────────┘
        │
        ▼
   ┌─────────────────────┐
   │ 5. Reorder/De-dup   │  Sıralama, kopya tespiti
   └─────────────────────┘
        │
        ▼
   Üst katmana teslim (IP paketi)
```

---

## LTE vs 5G NR PDCP Karşılaştırması

| Özellik | LTE | 5G NR |
|---------|-----|-------|
| **SN Boyutu** | 5/7/12/15 bit | 12/18 bit |
| **Integrity (DRB)** | Yok | Var (opsiyonel) |
| **Duplication** | Yok | Var (URLLC için) |
| **Ethernet Header Comp.** | Yok | Var (EHC) |
| **ROHC Profilleri** | Temel set | Genişletilmiş |
| **Out-of-order Delivery** | Opsiyonel | Standart (AM RLC ile) |
| **Reflective QoS** | Yok | Var |

---

## Güvenlik Algoritmaları

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ŞİFRELEME/BÜTÜNLÜK ALGORİTMALARI                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   LTE Algoritmaları (EEA/EIA):                                             │
│   ────────────────────────────                                             │
│   │ ID │ Algoritma │ Tip      │ Köken  │ Notlar                    │       │
│   ├────┼───────────┼──────────┼────────┼────────────────────────────│       │
│   │ 0  │ EEA0/EIA0 │ Null     │ -      │ Şifreleme yok (test amaçlı)│       │
│   │ 1  │ EEA1/EIA1 │ SNOW 3G  │ Avrupa │ Stream cipher             │       │
│   │ 2  │ EEA2/EIA2 │ AES-CTR  │ ABD    │ Block cipher (CTR mode)   │       │
│   │ 3  │ EEA3/EIA3 │ ZUC      │ Çin    │ Stream cipher             │       │
│                                                                             │
│   5G NR Algoritmaları (NEA/NIA):                                           │
│   ──────────────────────────────                                           │
│   │ ID │ Algoritma │ Tip      │ Köken  │ Notlar                    │       │
│   ├────┼───────────┼──────────┼────────┼────────────────────────────│       │
│   │ 0  │ NEA0/NIA0 │ Null     │ -      │ Şifreleme yok             │       │
│   │ 1  │ NEA1/NIA1 │ SNOW 3G  │ Avrupa │ LTE ile aynı              │       │
│   │ 2  │ NEA2/NIA2 │ AES-CTR  │ ABD    │ LTE ile aynı              │       │
│   │ 3  │ NEA3/NIA3 │ ZUC      │ Çin    │ ZUC 1.1 (güncellenmiş)    │       │
│                                                                             │
│   Algoritma seçimi:                                                        │
│   • UE ve network capabilities'e göre                                      │
│   • Mutual agreement ile belirlenir                                        │
│   • Genellikle AES tercih edilir (hardware desteği yaygın)                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## İlgili Dokümanlar

- [RLC Katmanı](04-rlc-layer.md) - Alt katman
- [SDAP Katmanı](06-sdap-layer.md) - Üst katman (5G)
- [Şifreleme Detayları](../05-SECURITY/02-encryption.md) - Güvenlik
- [Stack Genel Bakış](01-stack-overview.md) - Tüm katmanlar

---

## Referanslar

- 3GPP TS 36.323: E-UTRA PDCP specification (LTE)
- 3GPP TS 38.323: NR PDCP specification (5G)
- RFC 3095, RFC 4815: ROHC specifications

---

*PDCP katmanı, güvenlik ve verimlilik arasında denge kurar. Şifreleme ile gizliliği, ROHC ile bant genişliği tasarrufunu sağlar.*
