# Terimler Sözlüğü (Glossary)

Bu sözlük, telekomünikasyon alanında kullanılan tüm kısaltmaları ve teknik terimleri alfabetik sırayla içerir.

---

## Kullanım Kılavuzu

Her terim şu formatta sunulmuştur:
- **Kısaltma** - Tam Adı (İngilizce)
- Türkçe karşılığı ve kısa açıklama
- İlgili doküman referansı

---

## A

### AAA
**Authentication, Authorization, and Accounting**
Kimlik doğrulama, yetkilendirme ve hesap yönetimi. Kullanıcıların ağa erişimini kontrol eden sunucu sistemi.
→ [Güvenlik](05-SECURITY/01-authentication.md)

### ACK
**Acknowledgment**
Onay. Bir paketin başarıyla alındığını bildiren mesaj.
→ [Hata Düzeltme](04-RADIO/04-error-correction.md)

### ADC
**Analog-to-Digital Converter**
Analog-dijital dönüştürücü. Analog sinyalleri dijital verilere çevirir.
→ [PHY Katmanı](03-PROTOCOL-STACK/02-phy-layer.md)

### AES
**Advanced Encryption Standard**
Gelişmiş şifreleme standardı. 128-bit blok şifreleme algoritması.
→ [Şifreleme](05-SECURITY/02-encryption.md)

### AKA
**Authentication and Key Agreement**
Kimlik doğrulama ve anahtar anlaşması protokolü. SIM ve ağ arasında karşılıklı doğrulama sağlar.
→ [Kimlik Doğrulama](05-SECURITY/01-authentication.md)

### AM
**Acknowledged Mode**
Onaylı mod. RLC katmanında ARQ ile güvenilir iletim sağlayan mod.
→ [RLC Katmanı](03-PROTOCOL-STACK/04-rlc-layer.md)

### AMF
**Access and Mobility Management Function**
Erişim ve mobilite yönetim fonksiyonu. 5G'de MME'nin yerini alan bileşen.
→ [5G Mimarisi](02-ARCHITECTURE/02-5g-overview.md)

### APN
**Access Point Name**
Erişim noktası adı. Mobil cihazın bağlanacağı dış ağı tanımlar (örn: "internet").
→ [Çekirdek Ağ](02-ARCHITECTURE/03-core-network.md)

### ARQ
**Automatic Repeat Request**
Otomatik tekrar isteği. Hatalı veya kayıp paketlerin yeniden gönderilmesini sağlayan mekanizma.
→ [Hata Düzeltme](04-RADIO/04-error-correction.md)

### AUTN
**Authentication Token**
Kimlik doğrulama jetonu. AKA protokolünde ağın kendini doğrulaması için kullanılır.
→ [Kimlik Doğrulama](05-SECURITY/01-authentication.md)

---

## B

### BCCH
**Broadcast Control Channel**
Yayın kontrol kanalı. Hücre bilgilerinin tüm UE'lere yayınlandığı kanal.
→ [RAN](02-ARCHITECTURE/04-ran.md)

### BER
**Bit Error Rate**
Bit hata oranı. Alınan bitlerdeki hata yüzdesi.
→ [Hata Düzeltme](04-RADIO/04-error-correction.md)

### BLER
**Block Error Rate**
Blok hata oranı. Hatalı alınan transport blokların oranı.
→ [MAC Katmanı](03-PROTOCOL-STACK/03-mac-layer.md)

### BSR
**Buffer Status Report**
Tampon durum raporu. UE'nin göndermek istediği veri miktarını eNodeB'ye bildirmesi.
→ [MAC Katmanı](03-PROTOCOL-STACK/03-mac-layer.md)

### BWP
**Bandwidth Part**
Bant genişliği parçası. 5G'de enerji tasarrufu için kullanılan esnek bant genişliği atama.
→ [5G Mimarisi](02-ARCHITECTURE/02-5g-overview.md)

---

## C

### CA
**Carrier Aggregation**
Taşıyıcı birleştirme. Birden fazla frekans bandını birleştirerek daha yüksek hız sağlama.
→ [LTE Mimarisi](02-ARCHITECTURE/01-lte-overview.md)

### CCCH
**Common Control Channel**
Ortak kontrol kanalı. Bağlantı kurulmadan önce kontrol mesajları için kullanılır.
→ [RAN](02-ARCHITECTURE/04-ran.md)

### CQI
**Channel Quality Indicator**
Kanal kalitesi göstergesi. UE'nin eNodeB'ye bildirdiği sinyal kalitesi ölçümü.
→ [MAC Katmanı](03-PROTOCOL-STACK/03-mac-layer.md)

### CRC
**Cyclic Redundancy Check**
Döngüsel artıklık kontrolü. Veri bütünlüğünü kontrol eden hata tespit kodu.
→ [Hata Düzeltme](04-RADIO/04-error-correction.md)

### C-RNTI
**Cell Radio Network Temporary Identifier**
Hücre radyo ağı geçici tanımlayıcı. Bağlı UE'yi tanımlamak için kullanılır.
→ [MAC Katmanı](03-PROTOCOL-STACK/03-mac-layer.md)

### CSMA/CD
**Carrier Sense Multiple Access with Collision Detection**
Çarpışma algılamalı çoklu erişim. Ethernet'te (half-duplex) kullanılan erişim yöntemi.
→ [Ethernet](07-COMPARISON/03-ethernet-fiber-gpon.md)

---

## D

### DAC
**Digital-to-Analog Converter**
Dijital-analog dönüştürücü. Dijital verileri analog sinyallere çevirir.
→ [PHY Katmanı](03-PROTOCOL-STACK/02-phy-layer.md)

### DCI
**Downlink Control Information**
Downlink kontrol bilgisi. PDCCH'de taşınan scheduling ve kontrol bilgileri.
→ [MAC Katmanı](03-PROTOCOL-STACK/03-mac-layer.md)

### DCS
**Diameter Credit-control Server**
Diameter kredi kontrol sunucusu. Ön ödemeli hesapların gerçek zamanlı yönetimi.
→ [Çekirdek Ağ](02-ARCHITECTURE/03-core-network.md)

### DHCP
**Dynamic Host Configuration Protocol**
Dinamik host yapılandırma protokolü. IP adresi otomatik atama.
→ [IP/TCP](03-PROTOCOL-STACK/07-ip-tcp-udp.md)

### DL
**Downlink**
Aşağı yön. Baz istasyonundan telefona olan iletişim yönü.
→ [RAN](02-ARCHITECTURE/04-ran.md)

### DNN
**Data Network Name**
Veri ağı adı. 5G'de APN'in yerini alan kavram.
→ [5G Mimarisi](02-ARCHITECTURE/02-5g-overview.md)

### DRB
**Data Radio Bearer**
Veri radyo taşıyıcı. Kullanıcı verisi için radyo bağlantısı.
→ [PDCP Katmanı](03-PROTOCOL-STACK/05-pdcp-layer.md)

### DRX
**Discontinuous Reception**
Kesintili alım. Pil tasarrufu için UE'nin periyodik olarak uyku moduna geçmesi.
→ [MAC Katmanı](03-PROTOCOL-STACK/03-mac-layer.md)

---

## E

### E-CID
**Enhanced Cell ID**
Geliştirilmiş hücre kimliği. TA ve sinyal gücü kullanarak konum belirleme.
→ [Hücre Seçimi](04-RADIO/03-cell-selection.md)

### EEA
**EPS Encryption Algorithm**
EPS şifreleme algoritması. LTE'de kullanılan şifreleme algoritmaları (EEA0, EEA1, EEA2, EEA3).
→ [Şifreleme](05-SECURITY/02-encryption.md)

### EIA
**EPS Integrity Algorithm**
EPS bütünlük algoritması. LTE'de kullanılan bütünlük koruma algoritmaları.
→ [Şifreleme](05-SECURITY/02-encryption.md)

### EIR
**Equipment Identity Register**
Cihaz kimlik kaydı. IMEI numaralarının beyaz/kara listesini tutan veritabanı.
→ [Çekirdek Ağ](02-ARCHITECTURE/03-core-network.md)

### eNodeB (eNB)
**evolved NodeB**
Gelişmiş düğüm B. LTE baz istasyonu.
→ [RAN](02-ARCHITECTURE/04-ran.md)

### EPC
**Evolved Packet Core**
Gelişmiş paket çekirdeği. LTE çekirdek ağ mimarisi.
→ [LTE Mimarisi](02-ARCHITECTURE/01-lte-overview.md)

### EPS
**Evolved Packet System**
Gelişmiş paket sistemi. LTE erişim ağı + EPC'nin tamamı.
→ [LTE Mimarisi](02-ARCHITECTURE/01-lte-overview.md)

---

## F

### FDD
**Frequency Division Duplex**
Frekans bölmeli çift yönlü. Uplink ve downlink için farklı frekans bantları kullanma.
→ [PHY Katmanı](03-PROTOCOL-STACK/02-phy-layer.md)

### FEC
**Forward Error Correction**
İleri hata düzeltme. Ekstra bit ekleyerek alıcıda hata düzeltme imkanı sağlama.
→ [Hata Düzeltme](04-RADIO/04-error-correction.md)

### FFT
**Fast Fourier Transform**
Hızlı Fourier dönüşümü. OFDM demodülasyonunda kullanılan matematiksel işlem.
→ [PHY Katmanı](03-PROTOCOL-STACK/02-phy-layer.md)

### FCS
**Frame Check Sequence**
Çerçeve kontrol dizisi. Ethernet frame'inde CRC-32 checksum.
→ [Ethernet](07-COMPARISON/03-ethernet-fiber-gpon.md)

---

## G

### GBR
**Guaranteed Bit Rate**
Garantili bit hızı. Minimum bant genişliği garantisi olan bearer tipi.
→ [Çekirdek Ağ](02-ARCHITECTURE/03-core-network.md)

### GEM
**GPON Encapsulation Method**
GPON kapsülleme yöntemi. GPON'da veri paketleme formatı.
→ [GPON](07-COMPARISON/03-ethernet-fiber-gpon.md)

### gNB
**gNodeB**
5G baz istasyonu. eNodeB'nin 5G NR versiyonu.
→ [5G Mimarisi](02-ARCHITECTURE/02-5g-overview.md)

### GPON
**Gigabit Passive Optical Network**
Gigabit pasif optik ağ. Fiber optik erişim ağı teknolojisi.
→ [GPON](07-COMPARISON/03-ethernet-fiber-gpon.md)

### GPS
**Global Positioning System**
Küresel konumlama sistemi. Konum ve hassas zaman senkronizasyonu için kullanılan uydu sistemi.
→ [Zaman Senkronizasyonu](06-TIMING-SYNC/01-gps-ptp-synce.md)

### GTP
**GPRS Tunneling Protocol**
GPRS tünelleme protokolü. Çekirdek ağda kullanıcı verisi taşıma protokolü.
→ [Çekirdek Ağ](02-ARCHITECTURE/03-core-network.md)

### GTP-U
**GTP User Plane**
GTP kullanıcı düzlemi. Kullanıcı verisi taşıma.
→ [Çekirdek Ağ](02-ARCHITECTURE/03-core-network.md)

### GUTI
**Globally Unique Temporary Identity**
Küresel benzersiz geçici kimlik. IMSI yerine kullanılan geçici tanımlayıcı.
→ [Kimlik Doğrulama](05-SECURITY/01-authentication.md)

---

## H

### HARQ
**Hybrid Automatic Repeat Request**
Hibrit otomatik tekrar isteği. FEC + ARQ kombinasyonu, soft combining ile hızlı hata düzeltme.
→ [Hata Düzeltme](04-RADIO/04-error-correction.md)

### HO
**Handover**
Devir teslim. UE'nin bir hücreden diğerine geçişi.
→ [Hücre Seçimi](04-RADIO/03-cell-selection.md)

### HPLMN
**Home Public Land Mobile Network**
Ev PLMN. Abonenin kayıtlı olduğu operatör ağı.
→ [Kimlik Doğrulama](05-SECURITY/01-authentication.md)

### HSS
**Home Subscriber Server**
Ev abone sunucusu. Abone bilgilerini tutan merkezi veritabanı.
→ [Çekirdek Ağ](02-ARCHITECTURE/03-core-network.md)

---

## I

### ICCID
**Integrated Circuit Card Identifier**
Entegre devre kartı tanımlayıcı. SIM kartın seri numarası.
→ [Kimlik Doğrulama](05-SECURITY/01-authentication.md)

### IFFT
**Inverse Fast Fourier Transform**
Ters hızlı Fourier dönüşümü. OFDM modülasyonunda kullanılır.
→ [PHY Katmanı](03-PROTOCOL-STACK/02-phy-layer.md)

### IMEI
**International Mobile Equipment Identity**
Uluslararası mobil cihaz kimliği. Cihazın 15 haneli benzersiz numarası.
→ [Kimlik Doğrulama](05-SECURITY/01-authentication.md)

### IMS
**IP Multimedia Subsystem**
IP multimedya alt sistemi. VoLTE ve video çağrı altyapısı.
→ [Çekirdek Ağ](02-ARCHITECTURE/03-core-network.md)

### IMSI
**International Mobile Subscriber Identity**
Uluslararası mobil abone kimliği. SIM karttaki 15 haneli benzersiz abone numarası.
→ [Kimlik Doğrulama](05-SECURITY/01-authentication.md)

### INT
**Interconnect**
Bağlantı noktası. Diğer operatörler ve internete bağlantı.
→ [Çekirdek Ağ](02-ARCHITECTURE/03-core-network.md)

### IP
**Internet Protocol**
İnternet protokolü. Ağ katmanı adresleme ve yönlendirme protokolü.
→ [IP/TCP](03-PROTOCOL-STACK/07-ip-tcp-udp.md)

---

## K

### Ki
**Subscriber Authentication Key**
Abone kimlik doğrulama anahtarı. SIM ve HSS'de saklanan gizli 128-bit anahtar.
→ [Kimlik Doğrulama](05-SECURITY/01-authentication.md)

### KASME
**Key Access Security Management Entity**
Erişim güvenlik yönetimi anahtarı. LTE'de ana oturum anahtarı.
→ [Şifreleme](05-SECURITY/02-encryption.md)

---

## L

### LCID
**Logical Channel ID**
Mantıksal kanal kimliği. MAC PDU içinde kanalları ayırt etmek için kullanılır.
→ [MAC Katmanı](03-PROTOCOL-STACK/03-mac-layer.md)

### LCP
**Logical Channel Prioritization**
Mantıksal kanal önceliklendirme. MAC'te farklı bearerların öncelik sıralaması.
→ [MAC Katmanı](03-PROTOCOL-STACK/03-mac-layer.md)

### LDPC
**Low-Density Parity-Check**
Düşük yoğunluklu eşlik kontrolü. 5G'de kullanılan FEC kodlama türü.
→ [Hata Düzeltme](04-RADIO/04-error-correction.md)

### LNA
**Low Noise Amplifier**
Düşük gürültülü yükselteç. Alıcıda zayıf sinyalleri güçlendiren devre.
→ [PHY Katmanı](03-PROTOCOL-STACK/02-phy-layer.md)

### LO
**Local Oscillator**
Yerel osilatör. RF sinyal üretimi için frekans kaynağı.
→ [PHY Katmanı](03-PROTOCOL-STACK/02-phy-layer.md)

### LTE
**Long Term Evolution**
Uzun vadeli evrim. 4G mobil iletişim standardı.
→ [LTE Mimarisi](02-ARCHITECTURE/01-lte-overview.md)

---

## M

### MAC
**Medium Access Control**
Ortam erişim kontrolü. Layer 2'de kaynak atama ve HARQ yönetimi.
→ [MAC Katmanı](03-PROTOCOL-STACK/03-mac-layer.md)

### MCC
**Mobile Country Code**
Mobil ülke kodu. IMSI'nin ilk 3 hanesi (örn: 286 = Türkiye).
→ [Kimlik Doğrulama](05-SECURITY/01-authentication.md)

### MCS
**Modulation and Coding Scheme**
Modülasyon ve kodlama şeması. Kanal kalitesine göre seçilen mod kombinasyonu.
→ [MAC Katmanı](03-PROTOCOL-STACK/03-mac-layer.md)

### MIMO
**Multiple Input Multiple Output**
Çoklu giriş çoklu çıkış. Birden fazla anten kullanarak kapasite artırma.
→ [Modülasyon](04-RADIO/01-modulation.md)

### MME
**Mobility Management Entity**
Mobilite yönetim birimi. LTE'de kontrol düzlemi işlemlerinden sorumlu ana bileşen.
→ [Çekirdek Ağ](02-ARCHITECTURE/03-core-network.md)

### MNC
**Mobile Network Code**
Mobil ağ kodu. IMSI'de operatörü tanımlayan 2-3 hane (örn: 01 = Turkcell).
→ [Kimlik Doğrulama](05-SECURITY/01-authentication.md)

### MSIN
**Mobile Subscriber Identification Number**
Mobil abone tanımlama numarası. IMSI'nin son 9-10 hanesi.
→ [Kimlik Doğrulama](05-SECURITY/01-authentication.md)

### MSISDN
**Mobile Station International Subscriber Directory Number**
Telefon numarası. +90 5XX XXX XXXX formatı.
→ [Kimlik Doğrulama](05-SECURITY/01-authentication.md)

---

## N

### NACK
**Negative Acknowledgment**
Olumsuz onay. Paketin hatalı alındığını veya eksik olduğunu bildiren mesaj.
→ [Hata Düzeltme](04-RADIO/04-error-correction.md)

### NAS
**Non-Access Stratum**
Erişim dışı katman. UE ile MME/AMF arasında doğrudan iletişim katmanı.
→ [Protokol Stack](03-PROTOCOL-STACK/01-stack-overview.md)

### NAT
**Network Address Translation**
Ağ adresi çevirisi. Özel IP adreslerini genel IP'ye dönüştürme.
→ [Çekirdek Ağ](02-ARCHITECTURE/03-core-network.md)

### NR
**New Radio**
Yeni radyo. 5G radyo erişim teknolojisi.
→ [5G Mimarisi](02-ARCHITECTURE/02-5g-overview.md)

### NRZ
**Non-Return-to-Zero**
Sıfıra dönmeme. Fiber optikte kullanılan basit modülasyon (ışık var/yok).
→ [GPON](07-COMPARISON/03-ethernet-fiber-gpon.md)

### NSA
**Non-Standalone**
Bağımsız olmayan. 5G NR'ın LTE çekirdek ağ ile çalışması.
→ [5G Mimarisi](02-ARCHITECTURE/02-5g-overview.md)

---

## O

### OCXO
**Oven-Controlled Crystal Oscillator**
Fırın kontrollü kristal osilatör. Yüksek hassasiyetli zaman kaynağı.
→ [Zaman Senkronizasyonu](06-TIMING-SYNC/01-gps-ptp-synce.md)

### OFDM
**Orthogonal Frequency Division Multiplexing**
Ortogonal frekans bölmeli çoğullama. LTE/5G'de temel modülasyon tekniği.
→ [Modülasyon](04-RADIO/01-modulation.md)

### OFDMA
**Orthogonal Frequency Division Multiple Access**
Ortogonal frekans bölmeli çoklu erişim. Çoklu kullanıcı için OFDM.
→ [Modülasyon](04-RADIO/01-modulation.md)

### OLT
**Optical Line Terminal**
Optik hat terminali. GPON'da operatör tarafındaki cihaz.
→ [GPON](07-COMPARISON/03-ethernet-fiber-gpon.md)

### ONT
**Optical Network Terminal**
Optik ağ terminali. GPON'da kullanıcı tarafındaki cihaz (modem).
→ [GPON](07-COMPARISON/03-ethernet-fiber-gpon.md)

### OTDOA
**Observed Time Difference of Arrival**
Gözlemlenen varış zaman farkı. Birden fazla hücreye göre konum belirleme.
→ [Hücre Seçimi](04-RADIO/03-cell-selection.md)

---

## P

### PA
**Power Amplifier**
Güç yükselteci. Verici devrede RF sinyali güçlendiren devre.
→ [PHY Katmanı](03-PROTOCOL-STACK/02-phy-layer.md)

### PAM
**Pulse Amplitude Modulation**
Darbe genlik modülasyonu. Ethernet'te kullanılan modülasyon (PAM-5, PAM-16).
→ [Ethernet](07-COMPARISON/03-ethernet-fiber-gpon.md)

### PBCH
**Physical Broadcast Channel**
Fiziksel yayın kanalı. Sistem bilgilerinin yayınlandığı kanal.
→ [PHY Katmanı](03-PROTOCOL-STACK/02-phy-layer.md)

### PCCH
**Paging Control Channel**
Çağrı kontrol kanalı. Idle moddaki UE'leri uyandırmak için kullanılır.
→ [RAN](02-ARCHITECTURE/04-ran.md)

### PCRF
**Policy and Charging Rules Function**
Politika ve ücretlendirme kuralları fonksiyonu. QoS ve tarife yönetimi.
→ [Çekirdek Ağ](02-ARCHITECTURE/03-core-network.md)

### PDCCH
**Physical Downlink Control Channel**
Fiziksel downlink kontrol kanalı. DCI'ların taşındığı kanal.
→ [PHY Katmanı](03-PROTOCOL-STACK/02-phy-layer.md)

### PDCP
**Packet Data Convergence Protocol**
Paket veri yakınsama protokolü. Şifreleme, header compression, handover yönetimi.
→ [PDCP Katmanı](03-PROTOCOL-STACK/05-pdcp-layer.md)

### PDN
**Packet Data Network**
Paket veri ağı. İnternet veya özel ağ.
→ [Çekirdek Ağ](02-ARCHITECTURE/03-core-network.md)

### PDSCH
**Physical Downlink Shared Channel**
Fiziksel downlink paylaşımlı kanal. Kullanıcı verisi taşıyan ana kanal.
→ [PHY Katmanı](03-PROTOCOL-STACK/02-phy-layer.md)

### PDU
**Protocol Data Unit**
Protokol veri birimi. Her katmanın veri paketi formatı.
→ [Protokol Stack](03-PROTOCOL-STACK/01-stack-overview.md)

### PGW (P-GW)
**PDN Gateway**
PDN geçidi. İnternete çıkış noktası, IP adresi atama.
→ [Çekirdek Ağ](02-ARCHITECTURE/03-core-network.md)

### PHR
**Power Headroom Report**
Güç payı raporu. UE'nin ne kadar daha fazla güç kullanabileceğini bildirmesi.
→ [Güç Kontrolü](04-RADIO/02-power-control.md)

### PHY
**Physical Layer**
Fiziksel katman. Modülasyon, kodlama, RF işlemleri.
→ [PHY Katmanı](03-PROTOCOL-STACK/02-phy-layer.md)

### PLMN
**Public Land Mobile Network**
Genel kara mobil ağı. Bir operatörün ağı (MCC + MNC).
→ [Kimlik Doğrulama](05-SECURITY/01-authentication.md)

### Polar Code
**Polar Kodlama**
5G kontrol kanallarında kullanılan FEC türü.
→ [Hata Düzeltme](04-RADIO/04-error-correction.md)

### PRS
**Positioning Reference Signal**
Konumlandırma referans sinyali. Konum belirleme için kullanılır.
→ [Hücre Seçimi](04-RADIO/03-cell-selection.md)

### PSS
**Primary Synchronization Signal**
Birincil senkronizasyon sinyali. Hücre aramasında ilk adım.
→ [Hücre Seçimi](04-RADIO/03-cell-selection.md)

### PTP
**Precision Time Protocol**
Hassas zaman protokolü. IEEE 1588, ağ üzerinden zaman senkronizasyonu.
→ [Zaman Senkronizasyonu](06-TIMING-SYNC/01-gps-ptp-synce.md)

### PUCCH
**Physical Uplink Control Channel**
Fiziksel uplink kontrol kanalı. ACK/NACK, CQI, SR taşıyan kanal.
→ [PHY Katmanı](03-PROTOCOL-STACK/02-phy-layer.md)

### PUSCH
**Physical Uplink Shared Channel**
Fiziksel uplink paylaşımlı kanal. Kullanıcı verisini taşıyan ana uplink kanalı.
→ [PHY Katmanı](03-PROTOCOL-STACK/02-phy-layer.md)

---

## Q

### QAM
**Quadrature Amplitude Modulation**
Karesel genlik modülasyonu. Faz ve genliği birlikte değiştiren modülasyon.
→ [Modülasyon](04-RADIO/01-modulation.md)

### QCI
**QoS Class Identifier**
QoS sınıf tanımlayıcı. LTE'de 1-9 arası servis sınıfları.
→ [Çekirdek Ağ](02-ARCHITECTURE/03-core-network.md)

### QFI
**QoS Flow Identifier**
QoS akış tanımlayıcı. 5G'de QoS flow'ları ayırt etmek için kullanılır.
→ [SDAP Katmanı](03-PROTOCOL-STACK/06-sdap-layer.md)

### QoS
**Quality of Service**
Servis kalitesi. Gecikme, hız, kayıp oranı gibi parametrelerin garantisi.
→ [Çekirdek Ağ](02-ARCHITECTURE/03-core-network.md)

### QPSK
**Quadrature Phase Shift Keying**
Karesel faz kaydırmalı modülasyon. 4 faz noktası, 2 bit/sembol.
→ [Modülasyon](04-RADIO/01-modulation.md)

---

## R

### RACH
**Random Access Channel**
Rastgele erişim kanalı. UE'nin ağa ilk bağlanma isteği gönderdiği kanal.
→ [MAC Katmanı](03-PROTOCOL-STACK/03-mac-layer.md)

### RAN
**Radio Access Network**
Radyo erişim ağı. Baz istasyonları ve radyo bağlantılarının tümü.
→ [RAN](02-ARCHITECTURE/04-ran.md)

### RAND
**Random Number**
Rastgele sayı. AKA protokolünde challenge olarak kullanılır.
→ [Kimlik Doğrulama](05-SECURITY/01-authentication.md)

### RB
**Resource Block**
Kaynak bloğu. LTE'de en küçük kaynak atama birimi (12 subcarrier × 1 slot).
→ [PHY Katmanı](03-PROTOCOL-STACK/02-phy-layer.md)

### RE
**Resource Element**
Kaynak elemanı. 1 subcarrier × 1 OFDM sembolü.
→ [PHY Katmanı](03-PROTOCOL-STACK/02-phy-layer.md)

### RES
**Response**
Yanıt. AKA protokolünde UE'nin challenge'a cevabı.
→ [Kimlik Doğrulama](05-SECURITY/01-authentication.md)

### RF
**Radio Frequency**
Radyo frekansı. Kablosuz iletişimde kullanılan elektromanyetik dalgalar.
→ [PHY Katmanı](03-PROTOCOL-STACK/02-phy-layer.md)

### RLC
**Radio Link Control**
Radyo bağlantı kontrolü. Segmentasyon, ARQ, sıralama.
→ [RLC Katmanı](03-PROTOCOL-STACK/04-rlc-layer.md)

### RLF
**Radio Link Failure**
Radyo bağlantı hatası. Sinyal kaybı durumu.
→ [Hücre Seçimi](04-RADIO/03-cell-selection.md)

### RNTI
**Radio Network Temporary Identifier**
Radyo ağı geçici tanımlayıcı. UE'yi tanımlamak için kullanılan 16-bit ID.
→ [MAC Katmanı](03-PROTOCOL-STACK/03-mac-layer.md)

### ROHC
**Robust Header Compression**
Dayanıklı başlık sıkıştırma. IP/UDP/RTP header'larını sıkıştırma.
→ [PDCP Katmanı](03-PROTOCOL-STACK/05-pdcp-layer.md)

### RRC
**Radio Resource Control**
Radyo kaynak kontrolü. UE ile eNodeB/gNB arasında kontrol mesajları.
→ [Protokol Stack](03-PROTOCOL-STACK/01-stack-overview.md)

### RSRP
**Reference Signal Received Power**
Referans sinyal alım gücü. Hücre sinyal gücü ölçümü (dBm).
→ [Hücre Seçimi](04-RADIO/03-cell-selection.md)

### RSRQ
**Reference Signal Received Quality**
Referans sinyal alım kalitesi. Sinyal/gürültü kalitesi ölçümü.
→ [Hücre Seçimi](04-RADIO/03-cell-selection.md)

### RSSI
**Received Signal Strength Indicator**
Alınan sinyal gücü göstergesi. Toplam alınan güç.
→ [Hücre Seçimi](04-RADIO/03-cell-selection.md)

### RTT
**Round Trip Time**
Gidiş-dönüş süresi. Paket gönderip ACK alma süresi.
→ [Hata Düzeltme](04-RADIO/04-error-correction.md)

---

## S

### SA
**Standalone**
Bağımsız. 5G NR'ın kendi çekirdek ağı (5GC) ile çalışması.
→ [5G Mimarisi](02-ARCHITECTURE/02-5g-overview.md)

### SC-FDMA
**Single Carrier Frequency Division Multiple Access**
Tek taşıyıcılı frekans bölmeli çoklu erişim. LTE uplink'te kullanılır.
→ [Modülasyon](04-RADIO/01-modulation.md)

### SCS
**Subcarrier Spacing**
Alt taşıyıcı aralığı. 5G'de esnek: 15, 30, 60, 120, 240 kHz.
→ [5G Mimarisi](02-ARCHITECTURE/02-5g-overview.md)

### SDAP
**Service Data Adaptation Protocol**
Servis veri adaptasyon protokolü. 5G'de QoS flow ↔ DRB eşlemesi.
→ [SDAP Katmanı](03-PROTOCOL-STACK/06-sdap-layer.md)

### SDU
**Service Data Unit**
Servis veri birimi. Üst katmandan gelen veri paketi.
→ [Protokol Stack](03-PROTOCOL-STACK/01-stack-overview.md)

### SGW (S-GW)
**Serving Gateway**
Servis geçidi. Kullanıcı düzlemi yönlendirme, handover anchor.
→ [Çekirdek Ağ](02-ARCHITECTURE/03-core-network.md)

### SIB
**System Information Block**
Sistem bilgi bloğu. Hücre yapılandırma bilgilerini taşıyan mesajlar.
→ [RAN](02-ARCHITECTURE/04-ran.md)

### SIM
**Subscriber Identity Module**
Abone kimlik modülü. IMSI ve Ki'yi saklayan akıllı kart.
→ [Kimlik Doğrulama](05-SECURITY/01-authentication.md)

### SINR
**Signal-to-Interference-plus-Noise Ratio**
Sinyal/girişim+gürültü oranı. Kanal kalitesi ölçümü (dB).
→ [Modülasyon](04-RADIO/01-modulation.md)

### SMF
**Session Management Function**
Oturum yönetim fonksiyonu. 5G'de SGW-C/PGW-C'nin yerini alan bileşen.
→ [5G Mimarisi](02-ARCHITECTURE/02-5g-overview.md)

### SN
**Sequence Number**
Sıra numarası. Paketleri sıralamak için kullanılan sayaç.
→ [RLC Katmanı](03-PROTOCOL-STACK/04-rlc-layer.md)

### SNOW3G
**Avrupa kökenli stream cipher**
LTE/5G şifrelemede kullanılan algoritma (EEA1/EIA1).
→ [Şifreleme](05-SECURITY/02-encryption.md)

### SO
**Segment Offset**
Segment ofseti. RLC segmentasyonunda parça pozisyonu.
→ [RLC Katmanı](03-PROTOCOL-STACK/04-rlc-layer.md)

### SR
**Scheduling Request**
Zamanlama isteği. UE'nin uplink kaynak talep etmesi.
→ [MAC Katmanı](03-PROTOCOL-STACK/03-mac-layer.md)

### SRB
**Signaling Radio Bearer**
Sinyalizasyon radyo taşıyıcı. Kontrol mesajları için radyo bağlantısı.
→ [PDCP Katmanı](03-PROTOCOL-STACK/05-pdcp-layer.md)

### SSS
**Secondary Synchronization Signal**
İkincil senkronizasyon sinyali. Cell ID belirleme.
→ [Hücre Seçimi](04-RADIO/03-cell-selection.md)

### SyncE
**Synchronous Ethernet**
Senkron Ethernet. Ethernet üzerinden frekans senkronizasyonu.
→ [Zaman Senkronizasyonu](06-TIMING-SYNC/01-gps-ptp-synce.md)

---

## T

### TA
**Timing Advance**
Zamanlama ilerlemesi. UE'nin uplink sinyalini erkenden göndermesi.
→ [Hücre Seçimi](04-RADIO/03-cell-selection.md)

### TAU
**Tracking Area Update**
İzleme alanı güncellemesi. UE'nin konumunu ağa bildirmesi.
→ [LTE Mimarisi](02-ARCHITECTURE/01-lte-overview.md)

### TB
**Transport Block**
Taşıma bloğu. MAC'ten PHY'ye iletilen veri bloğu.
→ [MAC Katmanı](03-PROTOCOL-STACK/03-mac-layer.md)

### TCP
**Transmission Control Protocol**
İletim kontrol protokolü. Güvenilir, bağlantı tabanlı transport protokolü.
→ [IP/TCP](03-PROTOCOL-STACK/07-ip-tcp-udp.md)

### TDD
**Time Division Duplex**
Zaman bölmeli çift yönlü. Uplink ve downlink için aynı frekans, farklı zaman dilimleri.
→ [PHY Katmanı](03-PROTOCOL-STACK/02-phy-layer.md)

### TDMA
**Time Division Multiple Access**
Zaman bölmeli çoklu erişim. GPON uplink'te kullanılır.
→ [GPON](07-COMPARISON/03-ethernet-fiber-gpon.md)

### TM
**Transparent Mode**
Şeffaf mod. RLC'de hiçbir işlem yapmadan geçirme modu.
→ [RLC Katmanı](03-PROTOCOL-STACK/04-rlc-layer.md)

### TPC
**Transmit Power Control**
İletim güç kontrolü. eNodeB'nin UE'ye güç ayarlama komutu göndermesi.
→ [Güç Kontrolü](04-RADIO/02-power-control.md)

### TTI
**Transmission Time Interval**
İletim zaman aralığı. LTE'de 1ms, scheduling periyodu.
→ [MAC Katmanı](03-PROTOCOL-STACK/03-mac-layer.md)

### Turbo Code
**Turbo Kodlama**
LTE'de kullanılan FEC türü. İki RSC encoder + interleaver.
→ [Hata Düzeltme](04-RADIO/04-error-correction.md)

---

## U

### UDP
**User Datagram Protocol**
Kullanıcı datagram protokolü. Bağlantısız, hafif transport protokolü.
→ [IP/TCP](03-PROTOCOL-STACK/07-ip-tcp-udp.md)

### UE
**User Equipment**
Kullanıcı cihazı. Mobil telefon, tablet veya modem.
→ [LTE Mimarisi](02-ARCHITECTURE/01-lte-overview.md)

### UL
**Uplink**
Yukarı yön. Telefondan baz istasyonuna olan iletişim yönü.
→ [RAN](02-ARCHITECTURE/04-ran.md)

### UM
**Unacknowledged Mode**
Onaysız mod. RLC'de ARQ olmadan iletim (VoLTE için).
→ [RLC Katmanı](03-PROTOCOL-STACK/04-rlc-layer.md)

### UPF
**User Plane Function**
Kullanıcı düzlemi fonksiyonu. 5G'de SGW-U/PGW-U'nun yerini alan bileşen.
→ [5G Mimarisi](02-ARCHITECTURE/02-5g-overview.md)

### URLLC
**Ultra-Reliable Low-Latency Communications**
Ultra güvenilir düşük gecikmeli iletişim. 5G use case'i (endüstri, otonom araç).
→ [5G Mimarisi](02-ARCHITECTURE/02-5g-overview.md)

### Uu
**Uu Interface**
LTE hava arayüzü. UE ile eNodeB arasındaki radyo bağlantısı.
→ [RAN](02-ARCHITECTURE/04-ran.md)

---

## V

### VoLTE
**Voice over LTE**
LTE üzerinden ses. IMS tabanlı yüksek kaliteli ses hizmeti.
→ [Çekirdek Ağ](02-ARCHITECTURE/03-core-network.md)

### VoNR
**Voice over NR**
5G NR üzerinden ses. 5G için VoLTE eşdeğeri.
→ [5G Mimarisi](02-ARCHITECTURE/02-5g-overview.md)

---

## W

### WDM
**Wavelength Division Multiplexing**
Dalga boyu bölmeli çoğullama. Fiber'da farklı dalga boylarında paralel iletim.
→ [GPON](07-COMPARISON/03-ethernet-fiber-gpon.md)

---

## X

### XRES
**Expected Response**
Beklenen yanıt. AKA'da HSS'in UE'den beklediği cevap.
→ [Kimlik Doğrulama](05-SECURITY/01-authentication.md)

---

## Z

### ZUC
**Çin kökenli stream cipher**
LTE/5G şifrelemede kullanılan algoritma (EEA3/EIA3).
→ [Şifreleme](05-SECURITY/02-encryption.md)

---

## Hızlı Referans Tabloları

### Çekirdek Ağ Bileşenleri (LTE vs 5G)

| LTE (EPC) | 5G (5GC) | Görev |
|-----------|----------|-------|
| MME | AMF | Mobilite yönetimi |
| HSS | UDM | Abone veritabanı |
| SGW | UPF | Veri yönlendirme |
| PGW | UPF + SMF | İnternet çıkışı |
| PCRF | PCF | Politika kuralları |

### Protokol Katmanları

| Katman | Kısaltma | Ana Görev |
|--------|----------|-----------|
| Physical | PHY | Modülasyon, RF |
| Medium Access Control | MAC | Scheduling, HARQ |
| Radio Link Control | RLC | Segmentasyon, ARQ |
| Packet Data Convergence | PDCP | Şifreleme, sıkıştırma |
| Service Data Adaptation | SDAP | QoS mapping (5G only) |

### Tanımlayıcılar

| ID | Uzunluk | Açıklama |
|----|---------|----------|
| IMSI | 15 hane | Abone kimliği |
| IMEI | 15 hane | Cihaz kimliği |
| RNTI | 16 bit | Geçici radyo ID |
| GUTI | 80 bit | Geçici küresel ID |
| QFI | 6 bit | QoS flow ID |

---

*Bu sözlük, 3GPP spesifikasyonları (TS 23.401, TS 36.xxx, TS 38.xxx) referans alınarak hazırlanmıştır.*
