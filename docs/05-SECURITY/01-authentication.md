# Kimlik Doğrulama (Authentication)

## Özet

Mobil ağlarda kimlik doğrulama, abonenin ve ağın birbirini doğrulamasını sağlar. SIM kart, IMSI, ve AKA protokolü bu sürecin temel bileşenleridir. 5G'de güvenlik daha da güçlendirilmiştir.

---

## İlgili Terimler

[IMSI](../01-GLOSSARY.md#i), [IMEI](../01-GLOSSARY.md#i), [SIM](../01-GLOSSARY.md#s), [AKA](../01-GLOSSARY.md#a), [TMSI](../01-GLOSSARY.md#t), [GUTI](../01-GLOSSARY.md#g), [SUPI](../01-GLOSSARY.md#s), [SUCI](../01-GLOSSARY.md#s)

---

## Temel Tanımlayıcılar

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         MOBİL TANIMLAYICILAR                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   IMSI (International Mobile Subscriber Identity):                         │
│   ──────────────────────────────────────────────                           │
│   • Abonenin global benzersiz kimliği                                      │
│   • 15 haneli sayı                                                         │
│   • SIM kartta saklanır                                                    │
│                                                                             │
│   Format: MCC + MNC + MSIN                                                 │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  286      01         1234567890                                     │  │
│   │  MCC      MNC        MSIN                                           │  │
│   │  (Türkiye) (Turkcell) (Abone numarası)                              │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   Türkiye MNC Kodları:                                                     │
│   • 01: Turkcell                                                           │
│   • 02: Vodafone                                                           │
│   • 03: Türk Telekom (Avea)                                                │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   IMEI (International Mobile Equipment Identity):                          │
│   ────────────────────────────────────────────────                         │
│   • Cihazın benzersiz kimliği                                              │
│   • 15 haneli sayı                                                         │
│   • Cihazda (donanımda) saklanır                                           │
│                                                                             │
│   Format: TAC + SNR + Check Digit                                          │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  35345678      901234     5                                         │  │
│   │  TAC           SNR        Check                                     │  │
│   │  (Üretici+Model) (Seri No) (Doğrulama)                              │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   Kullanım: Çalıntı cihaz engelleme (EIR ile)                              │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   TMSI/GUTI (Geçici Kimlikler):                                            │
│   ──────────────────────────────                                           │
│   • IMSI'yi korumak için geçici kimlik                                     │
│   • Sık sık değiştirilir                                                   │
│   • LTE: GUTI (Globally Unique Temporary ID)                               │
│   • 5G: 5G-GUTI                                                            │
│                                                                             │
│   GUTI = GUMMEI + M-TMSI                                                   │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │ MCC│MNC│MME Group│MME Code│    M-TMSI (32 bit)                      │  │
│   │────────────────────────────────────────────────────────────────────│  │
│   │         GUMMEI              │                                       │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## SIM Kart

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            SIM KART                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   SIM = Subscriber Identity Module                                         │
│                                                                             │
│   Fiziksel Boyutlar:                                                       │
│   ┌────────────────────────────────────────────────────────────────────┐   │
│   │ Full SIM (1FF)   Mini SIM (2FF)   Micro SIM (3FF)   Nano SIM (4FF) │   │
│   │ 85×54 mm         25×15 mm         15×12 mm          12.3×8.8 mm    │   │
│   │ (Eski)           (Yaygın değil)   (Orta)            (Modern) ✓     │   │
│   └────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│   eSIM: Fiziksel değil, yazılımsal SIM (embedded)                          │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   SIM İçeriği:                                                             │
│   ─────────────                                                            │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │ IMSI         │ Abone kimliği                                        │  │
│   │ Ki           │ 128-bit gizli anahtar (asla dışarı çıkmaz!)          │  │
│   │ OPc          │ Operatör anahtarı (türetilmiş)                       │  │
│   │ PLMN List    │ İzin verilen operatörler                             │  │
│   │ HPLMN        │ Ev operatörü                                         │  │
│   │ ACC          │ Erişim sınıfı                                        │  │
│   │ Phonebook    │ Kişiler (opsiyonel)                                  │  │
│   │ SMS Storage  │ Mesajlar (opsiyonel)                                 │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   Ki (Secret Key):                                                         │
│   • 128-bit şifreleme anahtarı                                             │
│   • SIM'den asla çıkmaz                                                    │
│   • HSS/UDM'de de aynı kopya bulunur                                       │
│   • Tüm güvenlik buradan türetilir                                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## AKA Protokolü

### LTE AKA (Authentication and Key Agreement)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         LTE AKA PROTOKOLÜ                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   UE (SIM)              MME                   HSS                           │
│      │                    │                     │                           │
│      │ Attach Request     │                     │                           │
│      │ (IMSI/GUTI)        │                     │                           │
│      │ ──────────────────►│                     │                           │
│      │                    │                     │                           │
│      │                    │ Auth Info Request   │                           │
│      │                    │ (IMSI)              │                           │
│      │                    │ ───────────────────►│                           │
│      │                    │                     │                           │
│      │                    │                     │ RAND, AUTN, XRES,         │
│      │                    │                     │ KASME üret                │
│      │                    │                     │                           │
│      │                    │ Auth Info Response  │                           │
│      │                    │ (AV = RAND, AUTN,   │                           │
│      │                    │  XRES, KASME)       │                           │
│      │                    │ ◄───────────────────│                           │
│      │                    │                     │                           │
│      │ Auth Request       │                     │                           │
│      │ (RAND, AUTN)       │                     │                           │
│      │ ◄──────────────────│                     │                           │
│      │                    │                     │                           │
│      │ SIM: AUTN doğrula  │                     │                           │
│      │ (Ağı doğrula)      │                     │                           │
│      │ RES = f2(Ki, RAND) │                     │                           │
│      │                    │                     │                           │
│      │ Auth Response      │                     │                           │
│      │ (RES)              │                     │                           │
│      │ ──────────────────►│                     │                           │
│      │                    │                     │                           │
│      │                    │ RES = XRES ?        │                           │
│      │                    │ Evet → Auth OK      │                           │
│      │                    │                     │                           │
│      ▼                    ▼                     ▼                           │
│                                                                             │
│   Sonuç: Karşılıklı kimlik doğrulama tamamlandı                            │
│          Şifreleme anahtarları türetildi (KASME → KeNB → KRRCenc, KUPenc)  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Authentication Vector (AV) Oluşturma

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    AUTHENTICATION VECTOR (HSS'de)                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Girdiler:                                                                │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │ Ki       │ 128-bit gizli anahtar (SIM'den kopya)                    │  │
│   │ OPc      │ Operatör değeri                                          │  │
│   │ SQN      │ Sequence number (replay attack önleme)                   │  │
│   │ AMF      │ Authentication Management Field                          │  │
│   │ RAND     │ 128-bit rastgele sayı (her seferinde yeni)               │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   Milenage Fonksiyonları (AES tabanlı):                                    │
│                                                                             │
│                    ┌───────────────────────────────────────┐               │
│   Ki + OPc + RAND ─┤ f1: MAC (Message Auth Code)          ├─► AUTN içinde  │
│                    │ f2: RES/XRES (Response)              │                │
│                    │ f3: CK (Cipher Key)                  │                │
│                    │ f4: IK (Integrity Key)               │                │
│                    │ f5: AK (Anonymity Key)               │                │
│                    └───────────────────────────────────────┘               │
│                                                                             │
│   Çıktılar (Authentication Vector):                                        │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │ RAND  │ 128-bit rastgele challenge                                  │  │
│   │ AUTN  │ (SQN⊕AK) || AMF || MAC                                      │  │
│   │       │ (Ağ doğrulama için)                                         │  │
│   │ XRES  │ Beklenen response (RES ile karşılaştırılacak)               │  │
│   │ KASME │ Master key (CK, IK'dan türetilir)                           │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   LTE Key Hierarchy:                                                       │
│                                                                             │
│                         KASME                                              │
│                           │                                                │
│           ┌───────────────┼───────────────┐                                │
│           ▼               ▼               ▼                                │
│        KNASenc         KNASint         KeNB                                │
│        (NAS şifre)     (NAS bütünlük)    │                                 │
│                                          │                                 │
│                          ┌───────────────┼───────────────┐                 │
│                          ▼               ▼               ▼                 │
│                      KRRCenc         KRRCint         KUPenc                │
│                      (RRC şifre)    (RRC bütünlük)  (User plane)           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 5G AKA (5G-AKA)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         5G-AKA PROTOKÜLÜbr                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   5G'de Yenilikler:                                                        │
│   ─────────────────                                                        │
│   1. SUPI/SUCI: IMSI koruması                                              │
│   2. AUSF: Ayrı authentication fonksiyonu                                  │
│   3. Home Network kontrolü güçlendirildi                                   │
│   4. SEAF: Visited network'te security anchor                              │
│                                                                             │
│   SUPI (Subscription Permanent Identifier):                                │
│   • 5G'de IMSI yerine kullanılır                                           │
│   • IMSI formatı veya NAI formatı olabilir                                 │
│                                                                             │
│   SUCI (Subscription Concealed Identifier):                                │
│   • SUPI'nin şifrelenmiş hali                                              │
│   • ECIES (Elliptic Curve Integrated Encryption Scheme) ile               │
│   • Havada IMSI açık gitmez → Gizlilik koruması                            │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                                                                     │  │
│   │   LTE:  UE ────► IMSI (açık) ────► Network                          │  │
│   │         ↑                                                           │  │
│   │         Güvenlik açığı: IMSI catcher                                │  │
│   │                                                                     │  │
│   │   5G:   UE ────► SUCI (şifreli) ────► Network (AUSF)                │  │
│   │                                            │                        │  │
│   │                                            ▼                        │  │
│   │                                       SUPI (çözülür)                │  │
│   │                                                                     │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   5G-AKA Akışı:                                                            │
│                                                                             │
│   UE        SEAF (AMF)      AUSF         UDM/ARPF                          │
│    │            │             │              │                             │
│    │ Auth Req   │             │              │                             │
│    │ (SUCI)     │             │              │                             │
│    │ ──────────►│             │              │                             │
│    │            │ Auth Req    │              │                             │
│    │            │ (SUCI)      │              │                             │
│    │            │ ───────────►│              │                             │
│    │            │             │ Auth Get Req │                             │
│    │            │             │ (SUCI)       │                             │
│    │            │             │ ────────────►│                             │
│    │            │             │              │ SUCI → SUPI                 │
│    │            │             │              │ AV üret                     │
│    │            │             │ Auth Get Res │                             │
│    │            │             │ (5G HE AV)   │                             │
│    │            │             │ ◄────────────│                             │
│    │            │ Auth Res    │              │                             │
│    │            │ (5G SE AV)  │              │                             │
│    │            │ ◄───────────│              │                             │
│    │ Auth Req   │             │              │                             │
│    │ (RAND,AUTN)│             │              │                             │
│    │ ◄──────────│             │              │                             │
│    │            │             │              │                             │
│    │ [USIM hesaplar]          │              │                             │
│    │            │             │              │                             │
│    │ Auth Res   │             │              │                             │
│    │ (RES*)     │             │              │                             │
│    │ ──────────►│             │              │                             │
│    │            │ Auth Confirm│              │                             │
│    │            │ (RES*)      │              │                             │
│    │            │ ───────────►│              │                             │
│    │            │             │ [Doğrula]    │                             │
│    │            │ Auth Confirm│              │                             │
│    │            │ Result      │              │                             │
│    │            │ ◄───────────│              │                             │
│    │            │             │              │                             │
│    ▼            ▼             ▼              ▼                             │
│                                                                             │
│   5G Key Hierarchy:                                                        │
│                                                                             │
│                         KAUSF                                              │
│                           │                                                │
│                         KSEAF                                              │
│                           │                                                │
│                         KAMF                                               │
│                           │                                                │
│           ┌───────────────┼───────────────┐                                │
│           ▼               ▼               ▼                                │
│        KNASenc         KNASint         KgNB                                │
│                                          │                                 │
│                          ┌───────────────┼───────────────┐                 │
│                          ▼               ▼               ▼                 │
│                      KRRCenc         KRRCint         KUPenc/int            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## EIR (Equipment Identity Register)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              EIR                                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   EIR: Cihaz IMEI kontrolü yapan veritabanı                                │
│                                                                             │
│   Üç Liste:                                                                │
│   ──────────                                                               │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │ White List  │ Onaylı cihazlar, normal erişim                        │  │
│   │ Grey List   │ Takip edilen cihazlar, erişim var ama log tutulur     │  │
│   │ Black List  │ Engelli cihazlar, erişim yok (çalıntı, sahte)         │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   IMEI Kontrolü Akışı:                                                     │
│                                                                             │
│   UE              eNodeB/gNB           MME/AMF              EIR            │
│    │                  │                    │                  │            │
│    │ Attach (IMSI)    │                    │                  │            │
│    │ ────────────────►│                    │                  │            │
│    │                  │ Attach (IMSI)      │                  │            │
│    │                  │ ──────────────────►│                  │            │
│    │                  │                    │                  │            │
│    │ Identity Req     │                    │                  │            │
│    │ (IMEI iste)      │                    │                  │            │
│    │ ◄────────────────────────────────────│                  │            │
│    │                  │                    │                  │            │
│    │ Identity Res     │                    │                  │            │
│    │ (IMEI)           │                    │                  │            │
│    │ ────────────────────────────────────►│                  │            │
│    │                  │                    │                  │            │
│    │                  │                    │ ME Identity Check│            │
│    │                  │                    │ (IMEI)           │            │
│    │                  │                    │ ────────────────►│            │
│    │                  │                    │                  │            │
│    │                  │                    │                  │ [Kontrol]  │
│    │                  │                    │                  │            │
│    │                  │                    │ Check Result     │            │
│    │                  │                    │ (White/Grey/Black)│           │
│    │                  │                    │ ◄────────────────│            │
│    │                  │                    │                  │            │
│    │                  │                    │ [Karar ver]      │            │
│    │                  │                    │ White → Devam    │            │
│    │                  │                    │ Grey → Devam+Log │            │
│    │                  │                    │ Black → Reddet   │            │
│    ▼                  ▼                    ▼                  ▼            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## LTE vs 5G Güvenlik Karşılaştırması

| Özellik | LTE | 5G |
|---------|-----|-----|
| **Abone Kimliği** | IMSI (açık gönderilebilir) | SUPI/SUCI (şifreli) |
| **Auth Protokolü** | EPS-AKA | 5G-AKA, EAP-AKA' |
| **Home Network Kontrolü** | Zayıf | Güçlü (AUSF) |
| **User Plane Integrity** | Opsiyonel | Desteklenir |
| **Roaming Güvenliği** | Temel | Gelişmiş (SEPP) |
| **Key Derivation** | KASME tabanlı | KAUSF → KSEAF → KAMF |
| **Null Ciphering** | Mümkün | Kısıtlı |

---

## İlgili Dokümanlar

- [Şifreleme](02-encryption.md) - Şifreleme algoritmaları
- [PDCP Katmanı](../03-PROTOCOL-STACK/05-pdcp-layer.md) - Güvenlik uygulaması
- [Core Network](../02-ARCHITECTURE/03-core-network.md) - HSS, AUSF
- [5G Mimarisi](../02-ARCHITECTURE/02-5g-overview.md) - 5G güvenlik mimarisi

---

## Referanslar

- 3GPP TS 33.401: 3GPP System Architecture Evolution Security
- 3GPP TS 33.501: Security architecture for the 5G System
- 3GPP TS 35.206: MILENAGE Algorithm

---

*Kimlik doğrulama, mobil ağ güvenliğinin temelidir. 5G'de SUCI ile IMSI koruması önemli bir güvenlik iyileştirmesidir.*
