# ❌⭕ C ile Tic-Tac-Toe (Tek Oyunculu)

Konsolda bilgisayara karşı oynanan, C ile yazılmış klasik X-O-X oyunu. Oyuncu **X**, bilgisayar **O** ile oynar; üç işareti yan yana, alt alta veya çapraz dizen kazanır.

![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6)

## Nasıl çalışır?

- Hamle, 1–3 arası satır ve sütun numarası girilerek yapılır.
- Dolu bir hücre seçilirse hamle yeniden istenir.
- Bilgisayar boş hücreler arasından **rastgele** seçim yapar; bir strateji veya yapay zekâ kullanmaz.
- Her hamleden sonra kazanma ve beraberlik durumu kontrol edilir.

## Çalıştırma

Proje Windows'ta Dev-C++ 5.11 (MinGW GCC 4.9.2) ile geliştirilmiştir.

```bash
git clone https://github.com/UmutGuvenUslu/C-Tic-Tac-Toe-Tek-Oyunculu.git
```

`tic tac toe tek kisi.dev` dosyasını Dev-C++ ile açıp derleyin ve çalıştırın.

> Kod, Windows'a özgü `getch()` işlevini kullanır; bu haliyle Linux ve macOS'ta derlenmez.

## Dosyalar

```text
main.c                       Oyunun tamamı
Makefile.win                 Dev-C++ tarafından üretilen derleme dosyası
tic tac toe tek kisi.dev     Dev-C++ projesi
```
