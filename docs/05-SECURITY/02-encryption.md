# Şifreleme (Encryption)

## Özet

Mobil ağlarda şifreleme, veri gizliliğini ve bütünlüğünü sağlar. LTE ve 5G'de üç ana algoritma ailesi kullanılır: SNOW 3G, AES ve ZUC. Şifreleme PDCP katmanında uygulanır.

---

## İlgili Terimler

[AES](../01-GLOSSARY.md#a), [SNOW3G](../01-GLOSSARY.md#s), [ZUC](../01-GLOSSARY.md#z), [EEA](../01-GLOSSARY.md#e), [EIA](../01-GLOSSARY.md#e), [NEA](../01-GLOSSARY.md#n), [NIA](../01-GLOSSARY.md#n)

---

## Şifreleme Algoritmaları

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ŞİFRELEME ALGORİTMALARI                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   LTE Algoritmaları:                                                       │
│   ──────────────────                                                       │
│   │ ID │ Algoritma  │ Tip         │ Köken   │ Notlar                │      │
│   ├────┼────────────┼─────────────┼─────────┼───────────────────────┤      │
│   │ 0  │ EEA0/EIA0  │ Null        │ -       │ Şifreleme yok (test) │      │
│   │ 1  │ EEA1/EIA1  │ SNOW 3G     │ Avrupa  │ Stream cipher        │      │
│   │ 2  │ EEA2/EIA2  │ AES         │ ABD     │ Block cipher (CTR)   │      │
│   │ 3  │ EEA3/EIA3  │ ZUC         │ Çin     │ Stream cipher        │      │
│                                                                             │
│   5G NR Algoritmaları:                                                     │
│   ────────────────────                                                     │
│   │ ID │ Algoritma  │ Tip         │ Köken   │ Notlar                │      │
│   ├────┼────────────┼─────────────┼─────────┼───────────────────────┤      │
│   │ 0  │ NEA0/NIA0  │ Null        │ -       │ Şifreleme yok        │      │
│   │ 1  │ NEA1/NIA1  │ SNOW 3G     │ Avrupa  │ LTE ile aynı         │      │
│   │ 2  │ NEA2/NIA2  │ AES         │ ABD     │ LTE ile aynı         │      │
│   │ 3  │ NEA3/NIA3  │ ZUC 1.1     │ Çin     │ Güncellenmiş         │      │
│                                                                             │
│   EEA/EIA: EPS Encryption/Integrity Algorithm (LTE)                        │
│   NEA/NIA: NR Encryption/Integrity Algorithm (5G)                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Şifreleme İşlemi

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      ŞİFRELEME İŞLEMİ                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Stream Cipher Yaklaşımı (SNOW3G, ZUC):                                   │
│   ────────────────────────────────────────                                 │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                      KEYSTREAM GENERATOR                            │  │
│   │                                                                     │  │
│   │   Girdiler:                                                         │  │
│   │   ┌───────────────────────────────────────────────────────────┐     │  │
│   │   │ KEY (128-bit)   │ Şifreleme anahtarı                      │     │  │
│   │   │ COUNT (32-bit)  │ = HFN || PDCP SN (tekrar önleme)        │     │  │
│   │   │ BEARER (5-bit)  │ Radyo bearer kimliği                    │     │  │
│   │   │ DIRECTION (1b)  │ 0=UL, 1=DL                               │     │  │
│   │   │ LENGTH          │ Şifrelenecek veri uzunluğu              │     │  │
│   │   └───────────────────────────────────────────────────────────┘     │  │
│   │                                                                     │  │
│   │                              │                                      │  │
│   │                              ▼                                      │  │
│   │                    ┌─────────────────┐                              │  │
│   │                    │ Cipher Engine   │                              │  │
│   │                    │ (SNOW3G/ZUC)    │                              │  │
│   │                    └─────────────────┘                              │  │
│   │                              │                                      │  │
│   │                              ▼                                      │  │
│   │                        KEYSTREAM                                    │  │
│   │                    (mesaj uzunluğunda)                              │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                  │                                         │
│                                  ▼                                         │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │                                                                   │    │
│   │   PLAINTEXT ────────► XOR ────────► CIPHERTEXT                    │    │
│   │                        ▲                                          │    │
│   │                        │                                          │    │
│   │                   KEYSTREAM                                       │    │
│   │                                                                   │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│   Çözme (Decryption): Aynı işlem (XOR tersine çevrilebilir)                │
│   CIPHERTEXT XOR KEYSTREAM = PLAINTEXT                                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### AES-CTR (Block Cipher Mode)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         AES-CTR MODU                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   AES: 128-bit blok şifreleme                                              │
│   CTR: Counter mode (stream cipher gibi davranır)                          │
│                                                                             │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │                                                                   │    │
│   │   Counter 0        Counter 1        Counter 2        ...         │    │
│   │   (128-bit)        (128-bit)        (128-bit)                     │    │
│   │       │                │                │                         │    │
│   │       ▼                ▼                ▼                         │    │
│   │   ┌───────┐        ┌───────┐        ┌───────┐                     │    │
│   │   │ AES   │        │ AES   │        │ AES   │                     │    │
│   │   │(KEY)  │        │(KEY)  │        │(KEY)  │                     │    │
│   │   └───────┘        └───────┘        └───────┘                     │    │
│   │       │                │                │                         │    │
│   │       ▼                ▼                ▼                         │    │
│   │   KeyBlock 0       KeyBlock 1       KeyBlock 2                    │    │
│   │       │                │                │                         │    │
│   │       ▼                ▼                ▼                         │    │
│   │      XOR              XOR              XOR                        │    │
│   │       │                │                │                         │    │
│   │   Plaintext 0      Plaintext 1      Plaintext 2                   │    │
│   │       │                │                │                         │    │
│   │       ▼                ▼                ▼                         │    │
│   │   Ciphertext 0     Ciphertext 1     Ciphertext 2                  │    │
│   │                                                                   │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│                                                                             │
│   Counter = COUNT || BEARER || DIRECTION || 0...0                          │
│                                                                             │
│   Avantajlar:                                                              │
│   • Paralel işlenebilir                                                    │
│   • Rastgele erişim mümkün                                                 │
│   • Yaygın donanım desteği                                                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Bütünlük Koruması (Integrity Protection)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    BÜTÜNLÜK KORUMASI (Integrity)                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Amaç: Mesajın değiştirilmediğini doğrulama                               │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                      INTEGRITY ENGINE                               │  │
│   │                                                                     │  │
│   │   Girdiler:                                                         │  │
│   │   ┌───────────────────────────────────────────────────────────┐     │  │
│   │   │ KEY (128-bit)   │ Bütünlük anahtarı                       │     │  │
│   │   │ COUNT (32-bit)  │ = HFN || PDCP SN                        │     │  │
│   │   │ BEARER (5-bit)  │ Radyo bearer kimliği                    │     │  │
│   │   │ DIRECTION (1b)  │ 0=UL, 1=DL                               │     │  │
│   │   │ MESSAGE         │ Korunacak mesaj                         │     │  │
│   │   └───────────────────────────────────────────────────────────┘     │  │
│   │                                                                     │  │
│   │                              │                                      │  │
│   │                              ▼                                      │  │
│   │                    ┌─────────────────┐                              │  │
│   │                    │ Integrity Algo  │                              │  │
│   │                    │ (EIA1/EIA2/EIA3)│                              │  │
│   │                    └─────────────────┘                              │  │
│   │                              │                                      │  │
│   │                              ▼                                      │  │
│   │                    MAC-I (32-bit)                                   │  │
│   │           (Message Authentication Code)                             │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   Gönderici: MESSAGE + MAC-I gönderir                                      │
│   Alıcı: MAC-I'yı yeniden hesaplar, karşılaştırır                          │
│          Eşleşme → Mesaj değiştirilmemiş                                   │
│          Eşleşmeme → Mesaj atılır, güvenlik alarmı                         │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   LTE'de:                                                                  │
│   • SRB (Signaling Radio Bearer): Zorunlu                                  │
│   • DRB (Data Radio Bearer): Yok (sadece şifreleme)                        │
│                                                                             │
│   5G NR'de:                                                                │
│   • SRB: Zorunlu                                                           │
│   • DRB: Opsiyonel (konfigüre edilebilir)                                  │
│   • URLLC için önemli (veri manipülasyonu önleme)                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## SNOW 3G

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           SNOW 3G                                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Köken: Avrupa (ETSI/SAGE)                                                │
│   Tip: Stream cipher                                                       │
│   Anahtar: 128-bit                                                         │
│   IV: 128-bit                                                              │
│                                                                             │
│   Yapı:                                                                    │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                                                                     │  │
│   │   ┌─────────────────────────────────────────────────────────────┐   │  │
│   │   │                    LFSR (Linear Feedback Shift Register)    │   │  │
│   │   │                         16 × 32-bit state                   │   │  │
│   │   └─────────────────────────────────────────────────────────────┘   │  │
│   │                              │                                      │  │
│   │                              ▼                                      │  │
│   │   ┌─────────────────────────────────────────────────────────────┐   │  │
│   │   │                         FSM                                 │   │  │
│   │   │              (Finite State Machine)                         │   │  │
│   │   │                    3 × 32-bit registers                     │   │  │
│   │   │                    2 × S-boxes (Rijndael tabanlı)           │   │  │
│   │   └─────────────────────────────────────────────────────────────┘   │  │
│   │                              │                                      │  │
│   │                              ▼                                      │  │
│   │                    32-bit keystream word                            │  │
│   │                                                                     │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   Performans:                                                              │
│   • Yazılımda: ~2 Gbps (modern CPU)                                        │
│   • Donanımda: Düşük karmaşıklık                                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## ZUC

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              ZUC                                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Köken: Çin (Chinese Academy of Sciences)                                 │
│   Tip: Stream cipher                                                       │
│   Anahtar: 128-bit                                                         │
│   IV: 128-bit                                                              │
│                                                                             │
│   ZUC Versiyonları:                                                        │
│   • ZUC 1.0: Orijinal (LTE)                                                │
│   • ZUC 1.1: Güncellenmiş (5G NR)                                          │
│   • ZUC-256: 256-bit anahtar desteği (gelecek)                             │
│                                                                             │
│   Yapı:                                                                    │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                                                                     │  │
│   │   ┌─────────────────────────────────────────────────────────────┐   │  │
│   │   │                       LFSR                                  │   │  │
│   │   │                 16 × 31-bit state                           │   │  │
│   │   │           (GF(2^31-1) üzerinde)                             │   │  │
│   │   └─────────────────────────────────────────────────────────────┘   │  │
│   │                              │                                      │  │
│   │                              ▼                                      │  │
│   │   ┌─────────────────────────────────────────────────────────────┐   │  │
│   │   │                   Bit Reorganization (BR)                   │   │  │
│   │   └─────────────────────────────────────────────────────────────┘   │  │
│   │                              │                                      │  │
│   │                              ▼                                      │  │
│   │   ┌─────────────────────────────────────────────────────────────┐   │  │
│   │   │              Non-linear Function (F)                        │   │  │
│   │   │                  S-boxes + Linear mixing                    │   │  │
│   │   └─────────────────────────────────────────────────────────────┘   │  │
│   │                              │                                      │  │
│   │                              ▼                                      │  │
│   │                    32-bit keystream word                            │  │
│   │                                                                     │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   Çin pazarı için tercih edilen algoritma                                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Anahtar Türetme (Key Derivation)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    LTE KEY DERIVATION HİYERARŞİSİ                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                              Ki (SIM)                                       │
│                                 │                                           │
│                                 │ AKA Protokolü                             │
│                                 ▼                                           │
│                         ┌───────────────┐                                   │
│                         │ CK, IK (128b) │                                   │
│                         └───────────────┘                                   │
│                                 │                                           │
│                                 │ KDF (Key Derivation Function)             │
│                                 ▼                                           │
│                         ┌───────────────┐                                   │
│                         │  KASME (256b) │ ← NAS düzeyinde                   │
│                         └───────────────┘                                   │
│                                 │                                           │
│                  ┌──────────────┼──────────────┐                            │
│                  ▼              ▼              ▼                            │
│           ┌───────────┐  ┌───────────┐  ┌───────────┐                       │
│           │  KNASenc  │  │  KNASint  │  │   KeNB    │                       │
│           │ (128-bit) │  │ (128-bit) │  │ (256-bit) │                       │
│           └───────────┘  └───────────┘  └───────────┘                       │
│                                               │                             │
│                                               │ Handover'da                 │
│                                               │ KeNB* türetilir             │
│                                               │                             │
│                          ┌────────────────────┼────────────────────┐        │
│                          ▼                    ▼                    ▼        │
│                   ┌───────────┐        ┌───────────┐        ┌───────────┐   │
│                   │  KRRCenc  │        │  KRRCint  │        │  KUPenc   │   │
│                   │ (128-bit) │        │ (128-bit) │        │ (128-bit) │   │
│                   └───────────┘        └───────────┘        └───────────┘   │
│                                                                             │
│   KDF = HMAC-SHA-256 tabanlı                                               │
│                                                                             │
│   Anahtar Kullanımı:                                                       │
│   • KNASenc: NAS mesajları şifreleme                                       │
│   • KNASint: NAS mesajları bütünlük                                        │
│   • KRRCenc: RRC mesajları şifreleme                                       │
│   • KRRCint: RRC mesajları bütünlük                                        │
│   • KUPenc: User plane şifreleme                                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Şifreleme Katmanı

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ŞİFRELEME NEREDE UYGULANIR?                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                     User Plane                 Control Plane               │
│                                                                             │
│   IP             │ Plaintext │                │ Plaintext │               │
│                  └───────────┘                └───────────┘               │
│                       │                            │                       │
│   SDAP (5G)      ┌───────────┐                    │                       │
│                  │ QFI Mark  │                    │                       │
│                  └───────────┘                    │                       │
│                       │                            │                       │
│   PDCP          ┌─────────────────────────────────────────────────┐       │
│                 │  ┌───────────┐     ┌───────────┐                │       │
│                 │  │ ROHC      │     │           │                │       │
│                 │  │(Header    │     │           │                │       │
│                 │  │ Compress) │     │           │                │       │
│                 │  └───────────┘     └───────────┘                │       │
│                 │       │                  │                      │       │
│                 │       ▼                  ▼                      │       │
│                 │  ┌───────────────────────────────────────────┐  │       │
│                 │  │              CIPHERING                    │  │       │
│                 │  │         (EEA/NEA algoritması)             │  │       │
│                 │  └───────────────────────────────────────────┘  │       │
│                 │       │                  │                      │       │
│                 │       ▼                  ▼                      │       │
│                 │  ┌───────────────────────────────────────────┐  │       │
│                 │  │        INTEGRITY (SRB için zorunlu)       │  │       │
│                 │  │         (EIA/NIA algoritması)             │  │       │
│                 │  └───────────────────────────────────────────┘  │       │
│                 └─────────────────────────────────────────────────┘       │
│                       │                            │                       │
│   RLC            Şifrelenmiş                 Şifrelenmiş                   │
│   MAC            ◄──────────────────────────────────────►                  │
│   PHY                                                                      │
│                                                                             │
│   Hava Arayüzü:  ████████████████████████████████████                      │
│                  (Şifrelenmiş veri)                                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Algoritma Karşılaştırması

| Özellik | SNOW 3G | AES-CTR | ZUC |
|---------|---------|---------|-----|
| **Tip** | Stream | Block (CTR) | Stream |
| **Anahtar** | 128-bit | 128-bit | 128-bit |
| **Blok** | 32-bit word | 128-bit | 32-bit word |
| **Köken** | Avrupa | ABD | Çin |
| **Donanım** | Düşük | Yaygın | Orta |
| **Yazılım** | Hızlı | Çok Hızlı | Hızlı |
| **Güvenlik** | Kanıtlanmış | Kanıtlanmış | Kanıtlanmış |

---

## Güvenlik Modu Başlatma

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    GÜVENLİK MODU BAŞLATMA                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   UE              eNodeB/gNB            MME/AMF                             │
│    │                  │                    │                                │
│    │                  │ Security Mode      │                                │
│    │                  │ Command            │                                │
│    │ ◄────────────────────────────────────│                                │
│    │  (Selected algorithms:               │                                │
│    │   EEA2/EIA2, replayed                │                                │
│    │   UE security capabilities)          │                                │
│    │                  │                    │                                │
│    │ [Doğrula: UE capabilities             │                                │
│    │  değiştirilmemiş mi?]                 │                                │
│    │                  │                    │                                │
│    │ [NAS şifreleme ve                     │                                │
│    │  bütünlük başlat]                     │                                │
│    │                  │                    │                                │
│    │ Security Mode    │                    │                                │
│    │ Complete         │                    │                                │
│    │ (ilk şifreli msg)│                    │                                │
│    │ ────────────────────────────────────►│                                │
│    │                  │                    │                                │
│    │                  │                    │ [Doğrula]                      │
│    │                  │                    │                                │
│    │                  │                    │ AS güvenlik                    │
│    │                  │                    │ context oluştur                │
│    │                  │                    │                                │
│    │ AS Security Mode │                    │                                │
│    │ Command          │                    │                                │
│    │ ◄────────────────│                    │                                │
│    │                  │                    │                                │
│    │ [AS şifreleme ve │                    │                                │
│    │  bütünlük başlat]│                    │                                │
│    │                  │                    │                                │
│    │ AS Security Mode │                    │                                │
│    │ Complete         │                    │                                │
│    │ ────────────────►│                    │                                │
│    │                  │                    │                                │
│    ▼                  ▼                    ▼                                │
│                                                                             │
│   Sonuç: NAS ve AS düzeyinde şifreleme + bütünlük aktif                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## İlgili Dokümanlar

- [Kimlik Doğrulama](01-authentication.md) - AKA, anahtar türetme
- [PDCP Katmanı](../03-PROTOCOL-STACK/05-pdcp-layer.md) - Şifreleme uygulaması
- [Core Network](../02-ARCHITECTURE/03-core-network.md) - MME, HSS
- [5G Mimarisi](../02-ARCHITECTURE/02-5g-overview.md) - 5G güvenlik

---

## Referanslar

- 3GPP TS 33.401: 3GPP System Architecture Evolution Security
- 3GPP TS 33.501: Security architecture for 5G
- 3GPP TS 35.215: SNOW 3G specification
- 3GPP TS 35.221: AES specification
- 3GPP TS 35.222: ZUC specification

---

*Şifreleme, mobil iletişimde gizlilik ve bütünlüğün temelidir. Üç farklı algoritma seçeneği global uyumluluğu sağlar.*
