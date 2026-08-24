<div align="center">

# ❌⭕ C Tic-Tac-Toe (Tek Oyunculu / Yapay Zekaya Karşı)

**C dili ile geliştirilmiş, karar mekanizmasına sahip yapay zekaya (AI) karşı oynanan konsol tabanlı klasik Tic-Tac-Toe (X-O-X) oyunu.**

[![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen?style=for-the-badge)](https://github.com/UmutGuvenUslu/C-Tic-Tac-Toe-Tek-Oyunculu/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)
[![Language: C](https://img.shields.io/badge/Language-C99%20%7C%20C11-A8B9CC?style=for-the-badge&logo=c&logoColor=white)](https://en.wikipedia.org/wiki/C_(programming_language))
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=for-the-badge)](CONTRIBUTING.md)
[![GitHub Stars](https://img.shields.io/github/stars/UmutGuvenUslu/C-Tic-Tac-Toe-Tek-Oyunculu?style=for-the-badge&color=blue)](https://github.com/UmutGuvenUslu/C-Tic-Tac-Toe-Tek-Oyunculu/stargazers)

<p align="center">
  <a href="#-neden-bu-proje">Neden Bu Proje?</a> •
  <a href="#-oyun-döngüsü-ve-akış-şeması-game-loop">Oyun Döngüsü</a> •
  <a href="#-yapay-zeka-karar-akışı-ai-decision-flow">Yapay Zeka Mantığı</a> •
  <a href="#-temel-özellikler">Özellikler</a> •
  <a href="#-derleme-ve-çalıştırma">Derleme & Çalıştırma</a> •
  <a href="#-proje-dizin-yapısı">Dizin Yapısı</a>
</p>

</div>

---

## 🎯 Neden Bu Proje?

> **Problem:** Birçok konsol oyunu ya gereksiz harici kütüphanelere bağımlıdır ya da tek oyunculu modda gerçekçi olmayan, zayıf hamle mantıkları sunar. Temel C programlama becerilerini, bellek yönetimini ve algoritma mantığını somut bir oyun üzerinden pekiştirmek için sade ve optimize bir yapı gerekir.

**Çözüm:** **C-Tic-Tac-Toe-Tek-Oyunculu**, hiçbir harici ağır kütüphaneye ihtiyaç duymadan standart C kütüphaneleriyle yazılmış; hamle doğrulama, tahta kontrolü ve akıllı bilgisayar hamlesi üreten hafif, hızlı ve öğretici bir konsol uygulamasıdır.

---

## 🧠 Oyun Döngüsü ve Akış Şeması (Game Loop)

Uygulamanın başlangıcından oyunun sonuçlanmasına kadar olan ana döngüsü:

```mermaid
flowchart TD
    Start(["🎮 Oyun Başlar: 3x3 Tahta Sıfırlanır"]) --> RenderBoard["📺 Konsola 3x3 Tahtayı Çiz"]
    
    RenderBoard --> PlayerTurn["👤 Oyuncu Hamlesi (1-9 Arası Hücre Seç)"]
    PlayerTurn --> ValidatePlayer{"Seçilen Hücre Boş ve Geçerli mi?"}
    
    ValidatePlayer -- Hayır --> InvalidMove["⚠️ 'Geçersiz Hamle' Uyarısı Ver"]
    InvalidMove --> PlayerTurn
    
    ValidatePlayer -- Evet --> ApplyPlayer["Tahtaya 'X' İşaretini Yaz"]
    ApplyPlayer --> CheckWinPlayer{"Oyuncu Kazandı mı (3'lü Seri)?"}
    
    CheckWinPlayer -- Evet --> PlayerWins["🎉 Tebrikler! Oyuncu Kazandı!"]
    PlayerWins --> EndGame(["🏁 Oyun Bitti"])
    
    CheckWinPlayer -- Hayır --> CheckDraw1{"Tahtada Boş Yer Kaldı mı?"}
    CheckDraw1 -- Hayır --> DrawGame["🤝 Oyun Berabere!"]
    DrawGame --> EndGame
    
    CheckDraw1 -- Evet --> AITurn["🤖 Yapay Zeka (Bilgisayar) Hamlesi"]
    AITurn --> ApplyAI["Tahtaya 'O' İşaretini Yaz"]
    ApplyAI --> RenderBoard2["📺 Güncel Tahtayı Yazdır"]
    
    RenderBoard2 --> CheckWinAI{"Bilgisayar Kazandı mı?"}
    CheckWinAI -- Evet --> AIWins["💀 Bilgisayar Kazandı!"]
    AIWins --> EndGame
    
    CheckWinAI -- Hayır --> CheckDraw2{"Tahtada Boş Yer Kaldı mı?"}
    CheckDraw2 -- Hayır --> DrawGame
    CheckDraw2 -- Evet --> RenderBoard
```

---

## 🤖 Yapay Zeka Karar Akışı (AI Decision Flow)

Bilgisayarın en uygun hamleyi belirleme algoritması:

```mermaid
flowchart LR
    A["🤖 Bilgisayar Sırası"] --> B{"1. Hamlede Kazanabilir mi?"}
    B -- Evet --> C["Kazanma Hamlesini Yap"]
    B -- Hayır --> D{"2. Oyuncu Bir Sonraki Hamlede Kazanabilir mi?"}
    D -- Evet --> E["Oyuncunun Kazanmasını Engelle (Blokla)"]
    D -- Hayır --> F{"3. Merkez Hücre Boş mu?"}
    F -- Evet --> G["Merkeze Yerleş"]
    F -- Hayır --> H["Rastgele Boş Köşe / Kenar Seç"]
```

---

## ✨ Temel Özellikler

* 🎮 **Tek Oyunculu Deneyim:** Bilgisayar yapay zekasına karşı doğrudan mücadele.
* 🧠 **Karar Destekli AI:** Sadece rastgele oynamak yerine kazanma ve bloklama fırsatlarını değerlendiren algoritma.
* ⚡ **Ultra Hafif & Yüksek Hız:** C dilinin doğrudan donanım optimizasyonu sayesinde sıfır gecikmeli konsol deneyimi.
* 💻 **Platform Bağımsız Derleme:** GCC, Clang veya MSVC destekleyen tüm işletim sistemlerinde (Windows, Linux, macOS) derlenebilir.
* 🧼 **Temiz ve Modüler Kod Tabanı:** Fonksiyonel ayrım ile C programlama öğrenenler için anlaşılır yapı.

---

## 🛠️ Teknik Altyapı

| Bileşen | Teknoloji / Standart | Açıklama |
| :--- | :--- | :--- |
| **Dil** | C (C99 / C11) | Yüksek performanslı ve düşük seviyeli programlama |
| **Derleyici Desteği** | GCC, MinGW, Clang, MSVC | Standart C derleyicileri ile tam uyumluluk |
| **Derleme Otomasyonu** | Makefile.win / Dev-C++ | Windows ve POSIX ortamlarında hızlı derleme otomasyonu |
| **Arayüz** | CLI / Standart Konsol | Ek grafik bağımlılığı gerektirmeyen ASCII/metin tabanlı tahta |

---

## 📂 Proje Dizin Yapısı

```plaintext
C-Tic-Tac-Toe-Tek-Oyunculu/
├── 📄 main.c                      # Ana kaynak kod (Oyun döngüsü, tahta & AI mantığı)
├── 📄 Makefile.win                # Windows/MinGW derleme yapılandırması
├── 📄 tic tac toe tek kisi.dev    # Dev-C++ proje ayar dosyası
├── 📄 tic tac toe tek kisi.layout # Dev-C++ arayüz yerleşim dosyası
├── 📄 LICENSE                     # MIT Lisans dosyası
└── 📄 README.md                   # Proje dokümantasyonu
```

---

## 🚀 Derleme ve Çalıştırma

### Gereksinimler

* **GCC / MinGW** (veya herhangi bir C derleyicisi)
* **Make** aracı (Opsiyonel)

---

### Derleme Adımları

1. **Repoyu Klonlayın:**
   ```bash
   git clone [https://github.com/UmutGuvenUslu/C-Tic-Tac-Toe-Tek-Oyunculu.git](https://github.com/UmutGuvenUslu/C-Tic-Tac-Toe-Tek-Oyunculu.git)
   cd C-Tic-Tac-Toe-Tek-Oyunculu
   ```

2. **GCC ile Doğrudan Derleyin:**
   ```bash
   # Linux & macOS
   gcc main.c -o tictactoe

   # Windows (MinGW)
   gcc main.c -o "tic tac toe tek kisi.exe"
   ```

   *(Alternatif olarak Windows üzerinde `make -f Makefile.win` veya `mingw32-make -f Makefile.win` komutunu da kullanabilirsiniz.)*

3. **Oyunu Başlatın:**
   ```bash
   # Linux & macOS
   ./tictactoe

   # Windows
   .\tic tac toe tek kisi.exe
   ```

---

## 🤝 Katkıda Bulunma

Projeye katkıda bulunmak için:

1. Repoyu Fork'layın (`Fork`)
2. Yeni bir dal açın (`git checkout -b feature/MinimaxAI`)
3. Değişikliklerinizi commit edin (`git commit -m 'feat: Minimax yenilmez yapay zeka algoritması eklendi'`)
4. Dalınıza push yapın (`git push origin feature/MinimaxAI`)
5. Bir **Pull Request** açın

---

<div align="center">

Geliştirici: **[Umut Güven Uslu](https://github.com/UmutGuvenUslu)**

⭐ Projeyi beğendiyseniz yıldız vermeyi unutmayın!

</div>
