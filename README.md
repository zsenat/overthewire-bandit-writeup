<h1 align="center">🐧 OverTheWire Bandit Walkthrough</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Wargame-OverTheWire%20Bandit-orange" alt="wargame">
  <img src="https://img.shields.io/badge/Seviye-0%20→%2034-brightgreen" alt="levels">
  <img src="https://img.shields.io/badge/Dil-T%C3%BCrk%C3%A7e-red" alt="lang">
</p>

Bu repoda [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) wargame'inin **Level 0'dan Level 34'e kadar** tüm seviyelerini adım adım, ekran görüntüleriyle anlatıyorum.

**Bağlantı bilgileri**

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

- Sunucu: `bandit.labs.overthewire.org`
- Port: `2220`
- Kullanıcı adı: `banditN` (N = seviye numarası)
- Her seviyenin şifresi bir önceki seviyede bulunur.

<a id="icindekiler"></a>

## 📚 İçindekiler

- [Level 0 — SSH ile Sunucuya Bağlanma](#level-0)
- [Level 0 → Level 1 — readme Dosyasını Okumak](#level-0-1)
- [Level 1 → Level 2 — Adı "-" Olan Dosya](#level-1-2)
- [Level 2 → Level 3 — Adında Boşluk Olan Dosya](#level-2-3)
- [Level 3 → Level 4 — Gizli Dosya](#level-3-4)
- [Level 4 → Level 5 — Tek İnsan Tarafından Okunabilir Dosya](#level-4-5)
- [Level 5 → Level 6 — Özelliklere Göre Dosya Bulma](#level-5-6)
- [Level 6 → Level 7 — Sunucunun Tamamında Dosya Arama](#level-6-7)
- [Level 7 → Level 8 — Kelimenin Yanındaki Şifre](#level-7-8)
- [Level 8 → Level 9 — Yalnızca Bir Kez Geçen Satır](#level-8-9)
- [Level 9 → Level 10 — İkili Dosyadaki Okunabilir Metin](#level-9-10)
- [Level 10 → Level 11 — Base64 Çözme](#level-10-11)
- [Level 11 → Level 12 — ROT13 Çözme](#level-11-12)
- [Level 12 → Level 13 — Defalarca Sıkıştırılmış Hexdump](#level-12-13)
- [Level 13 → Level 14 — SSH Özel Anahtarı ile Giriş](#level-13-14)
- [Level 14 → Level 15 — Şifreyi Porta Göndermek](#level-14-15)
- [Level 15 → Level 16 — SSL/TLS ile Şifre Göndermek](#level-15-16)
- [Level 16 → Level 17 — Port Tarama ve SSL Servisi Bulma](#level-16-17)
- [Level 17 → Level 18 — İki Dosya Arasındaki Fark](#level-17-18)
- [Level 18 → Level 19 — Bizi Atan .bashrc](#level-18-19)
- [Level 19 → Level 20 — setuid İkili Dosya](#level-19-20)
- [Level 20 → Level 21 — suconnect ve Netcat Dinleyici](#level-20-21)
- [Level 21 → Level 22 — Cron Görevi İnceleme](#level-21-22)
- [Level 22 → Level 23 — Cron + md5 ile Üretilen Dosya Adı](#level-22-23)
- [Level 23 → Level 24 — Kendi Scriptimizi Cron'a Çalıştırtmak](#level-23-24)
- [Level 24 → Level 25 — 4 Haneli PIN Brute-Force](#level-24-25)
- [Level 25 → Level 26 — more → vi → Kabuktan Kaçış](#level-25-26)
- [Level 26 → Level 27 — bandit27-do ile Şifre Okuma](#level-26-27)
- [Level 27 → Level 28 — Git Deposunu Klonlamak](#level-27-28)
- [Level 28 → Level 29 — Git Geçmişinde Sızan Şifre](#level-28-29)
- [Level 29 → Level 30 — Git Dalları](#level-29-30)
- [Level 30 → Level 31 — Git Etiketleri](#level-30-31)
- [Level 31 → Level 32 — Uzak Depoya Push](#level-31-32)
- [Level 32 → Level 33 — UPPERCASE SHELL'den Kaçış](#level-32-33)
- [Level 33 → Level 34 — Son Seviye 🎉](#level-33-34)

---

<a id="level-0"></a>

## Level 0: SSH ile Sunucuya Bağlanma

#### Hedef
Sitede verilen bilgilerle (`bandit0` / `bandit0`, port **2220**) SSH üzerinden oyun sunucusuna bağlanmak.

![Level 0 görevi](images/level00/01.png)

#### Çözüm
Windows Terminal üzerinden `ssh` komutuyla bağlanıyoruz:

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

Komutun parçaları:

- `ssh` → Uzak bir Linux sunucusuna güvenli (şifreli) bağlantı kurar.
- `bandit0` → Bağlanacağımız kullanıcı adı.
- `@` → Kullanıcı adını sunucu adresinden ayırır.
- `bandit.labs.overthewire.org` → Sunucunun adresi.
- `-p 2220` → Bağlantının varsayılan 22 yerine **2220** numaralı porttan yapılacağını belirtir.

![Başarılı SSH girişi](images/level00/02.png)

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-0-1"></a>

## Level 0 → Level 1: readme Dosyasını Okumak

#### Hedef
Bir sonraki seviyenin şifresi, ev dizinindeki `readme` dosyasında saklanıyor.

#### Kullanılan Komutlar
- `pwd` → Bulunduğumuz dizinin tam yolunu gösterir.
- `ls` → Dizindeki dosya ve klasörleri listeler.
- `cat` → Bir dosyanın içeriğini ekrana yazdırır.

#### Çözüm
Önce nerede olduğumuza bakıp dosyaları listeliyoruz, ardından `readme` dosyasını okuyoruz:

```bash
pwd
ls
cat readme
```

![Ekran görüntüsü](images/level00/03.png)

Çıktının sonunda bir sonraki seviyenin şifresini elde ediyoruz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-1-2"></a>

## Level 1 → Level 2: Adı "-" Olan Dosya

#### Bağlantı
```bash
ssh bandit1@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit1_şifresi>
```

![Ekran görüntüsü](images/level01/01.png)

#### Hedef
Okunması gereken dosyanın adı `-`.

#### Çözüm
Linux'ta `-` karakteri genellikle komut seçeneklerini (option) belirtmek için kullanılır; `cat -` yazıldığında `cat` bunu dosya adı olarak değil **standart girdi (stdin)** olarak yorumlar ve bekler.

Bunu aşmak için dosyanın bulunduğumuz dizinde olduğunu açıkça belirtiyoruz:

- `.` → Bulunduğumuz dizin
- `/` → Bu dizinin içindeki dosya

```bash
cat ./-
```

![Ekran görüntüsü](images/level01/02.png)

Çıktıda bir sonraki seviyenin şifresini elde ediyoruz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-2-3"></a>

## Level 2 → Level 3: Adında Boşluk Olan Dosya

#### Bağlantı
```bash
ssh bandit2@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit2_şifresi>
```

![Ekran görüntüsü](images/level02/01.png)

#### Hedef
Okunması gereken dosyanın adı `--spaces in this filename--`.

#### Çözüm
Dosya adında boşluk olduğu için kabuk bu ifadeyi birden fazla argüman olarak algılar. Bunu önlemek için dosya adını `" "` içine alabilir ya da boşlukların önüne `\` koyabiliriz.

Dosya adı ayrıca `--` ile başladığı için bir önceki seviyedeki gibi `./` ekleyip adı çift tırnak içine alıyoruz:

```bash
cat "./--spaces in this filename--"
```

![Ekran görüntüsü](images/level02/02.png)

Çıktıda bir sonraki seviyenin şifresini elde ediyoruz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-3-4"></a>

## Level 3 → Level 4: Gizli Dosya

#### Bağlantı
```bash
ssh bandit3@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit3_şifresi>
```

![Ekran görüntüsü](images/level03/01.png)

#### Hedef
Şifre, `inhere` dizininde **gizli** bir dosyada saklanıyor.

#### Çözüm
Bulunduğumuz dizini kontrol ediyoruz:

```bash
pwd
```

![Ekran görüntüsü](images/level03/02.png)

`inhere`'nin var olduğunu ve bir klasör olduğunu doğruluyoruz:

```bash
ls
ls -la
```

![Ekran görüntüsü](images/level03/03.png)

Klasörün içine giriyoruz:

```bash
cd inhere
```

![Ekran görüntüsü](images/level03/04.png)

Linux'ta `.` ile başlayan dosyalar gizlidir ve düz `ls` ile görünmez. `-a` parametresi gizli dosyaları da listeler:

```bash
ls -la
```

![Ekran görüntüsü](images/level03/05.png)

`...Hiding-From-You` adlı gizli dosyayı okuyoruz:

```bash
cat ...Hiding-From-You
```

![Ekran görüntüsü](images/level03/06.png)

Çıktıda bir sonraki seviyenin şifresini elde ediyoruz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-4-5"></a>

## Level 4 → Level 5: Tek İnsan Tarafından Okunabilir Dosya

#### Bağlantı
```bash
ssh bandit4@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit4_şifresi>
```

![Ekran görüntüsü](images/level04/01.png)

#### Hedef
Şifre, `inhere` dizinindeki **tek human-readable (okunabilir metin)** dosyada saklanıyor.

#### Çözüm
```bash
pwd
ls
cd inhere
```

![Ekran görüntüsü](images/level04/02.png)
![Ekran görüntüsü](images/level04/03.png)
![Ekran görüntüsü](images/level04/04.png)

Dosyaların türünü tek tek açmak yerine `file` komutuyla hepsini kontrol ediyoruz:

```bash
file ./*
```

![Ekran görüntüsü](images/level04/05.png)

Diğer dosyalar `data` iken yalnızca `-file07` **ASCII text** olarak görünüyor; aradığımız dosya bu:

```bash
cat ./-file07
```

![Ekran görüntüsü](images/level04/06.png)

Çıktıda bir sonraki seviyenin şifresini elde ediyoruz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-5-6"></a>

## Level 5 → Level 6: Özelliklere Göre Dosya Bulma

#### Bağlantı
```bash
ssh bandit5@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit5_şifresi>
```

![Ekran görüntüsü](images/level05/01.png)

#### Hedef
Şifre, `inhere` altında aşağıdaki özelliklere sahip bir dosyada:
- human-readable
- 1033 byte boyutunda
- çalıştırılabilir değil

#### Çözüm
```bash
pwd
ls
cd inhere
ls
```

![Ekran görüntüsü](images/level05/02.png)
![Ekran görüntüsü](images/level05/03.png)
![Ekran görüntüsü](images/level05/04.png)
![Ekran görüntüsü](images/level05/05.png)

Çok sayıda `maybehereXX` klasörü olduğu için elle aramak yerine `find` kullanıyoruz:

```bash
find . -type f -size 1033c ! -executable
```

- `-type f` → Sadece dosyalar
- `-size 1033c` → Tam 1033 byte (`c` = byte)
- `! -executable` → Çalıştırılabilir olmayanlar

![Ekran görüntüsü](images/level05/06.png)

Bulunan dosyayı okuyoruz:

```bash
cat ./maybehere07/.file2
```

![Ekran görüntüsü](images/level05/07.png)

Çıktıda bir sonraki seviyenin şifresini elde ediyoruz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-6-7"></a>

## Level 6 → Level 7: Sunucunun Tamamında Dosya Arama

#### Bağlantı
```bash
ssh bandit6@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit6_şifresi>
```

![Ekran görüntüsü](images/level06/01.png)

#### Hedef
Şifre sunucuda **herhangi bir yerde**, şu özelliklere sahip bir dosyada:
- sahibi `bandit7` kullanıcısı
- grubu `bandit6`
- 33 byte boyutunda

#### Çözüm
```bash
pwd
```

![Ekran görüntüsü](images/level06/02.png)

Kök dizinden (`/`) başlayarak arıyoruz:

```bash
find / -user bandit7 -group bandit6 -size 33c
```

![Ekran görüntüsü](images/level06/03.png)

Çıktıda çok sayıda `Permission denied` satırı geliyor; bunların arasında `/var/lib/dpkg/info/bandit7.password` dosyası dikkat çekiyor.

![Ekran görüntüsü](images/level06/04.png)

> 💡 İpucu: `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null` yazılırsa hata mesajları gizlenir ve sadece sonuç görünür.

Dosyayı okuyoruz:

```bash
cat /var/lib/dpkg/info/bandit7.password
```

![Ekran görüntüsü](images/level06/05.png)

Çıktıda bir sonraki seviyenin şifresini elde ediyoruz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-7-8"></a>

## Level 7 → Level 8: Kelimenin Yanındaki Şifre

#### Bağlantı
```bash
ssh bandit7@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit7_şifresi>
```

![Ekran görüntüsü](images/level07/01.png)

#### Hedef
Şifre, `data.txt` dosyasında **millionth** kelimesinin yanında saklanıyor.

#### Çözüm
Dosya çok büyük olduğu için `grep` ile doğrudan kelimeyi arıyoruz:

```bash
grep "millionth" data.txt
```

![Ekran görüntüsü](images/level07/02.png)

Çıktıda bir sonraki seviyenin şifresini elde ediyoruz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-8-9"></a>

## Level 8 → Level 9: Yalnızca Bir Kez Geçen Satır

#### Bağlantı
```bash
ssh bandit8@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit8_şifresi>
```

![Ekran görüntüsü](images/level08/01.png)

#### Hedef
Şifre, `data.txt` dosyasında **yalnızca bir kez geçen** satır.

#### Çözüm
`uniq` komutu yalnızca **yan yana** duran aynı satırları karşılaştırabilir. Bu yüzden `cat` ile `uniq`'i tek başına kullanmak sonuç vermez. Önce `sort` ile aynı satırları yan yana getiriyor, ardından `uniq -u` ile sadece bir kez geçen satırı alıyoruz:

```bash
cat data.txt | sort | uniq -u
```

![Ekran görüntüsü](images/level08/02.png)

Çıktıda bir sonraki seviyenin şifresini elde ediyoruz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-9-10"></a>

## Level 9 → Level 10: İkili Dosyadaki Okunabilir Metin

#### Bağlantı
```bash
ssh bandit9@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit9_şifresi>
```

![Ekran görüntüsü](images/level09/01.png)

#### Hedef
Şifre, `data.txt` içindeki birkaç okunabilir metin dizisinden birinde ve önünde birkaç `=` karakteri var. Dosyanın büyük kısmı anlamsız ikili veri.

#### Çözüm
`strings` komutu ikili dosyadan sadece okunabilir karakter dizilerini çıkarır; ardından `grep` ile `=` içerenleri filtreliyoruz:

```bash
strings data.txt | grep "=="
```

![Ekran görüntüsü](images/level09/02.png)

Kontrol amaçlı `===` ile de arıyoruz; aynı sonuç geliyor:

```bash
strings data.txt | grep "==="
```

![Ekran görüntüsü](images/level09/03.png)

Çıktıda bir sonraki seviyenin şifresini elde ediyoruz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-10-11"></a>

## Level 10 → Level 11: Base64 Çözme

#### Bağlantı
```bash
ssh bandit10@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit10_şifresi>
```

![Ekran görüntüsü](images/level10/01.png)

#### Hedef
Şifre, **base64** ile kodlanmış veri içeren `data.txt` dosyasında.

#### Çözüm
Önce dosyanın içeriğine bakıyoruz; base64 formatında kodlanmış bir metin görüyoruz:

```bash
cat data.txt
```

![Ekran görüntüsü](images/level10/02.png)

`base64 -d` (decode) ile çözüyoruz:

```bash
base64 -d data.txt
```

![Ekran görüntüsü](images/level10/03.png)

Çıktıda bir sonraki seviyenin şifresini elde ediyoruz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-11-12"></a>

## Level 11 → Level 12: ROT13 Çözme

#### Bağlantı
```bash
ssh bandit11@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit11_şifresi>
```

#### Hedef
Şifre, tüm küçük (a-z) ve büyük (A-Z) harflerin **13 pozisyon döndürüldüğü** `data.txt` dosyasında. Yani metin ROT13 ile kodlanmış.

#### Çözüm
Linux'ta bunu `tr` (karakter çevirme) komutuyla çözebiliriz.

İlk denemede aralıkları yanlış yazdığımız için `tr` hata verdi:

```bash
cat data.txt | tr 'A-Za-z' 'N-Za-zM-Am-a'
# tr: range-endpoints of 'M-A' are in reverse collating sequence order
```

![Ekran görüntüsü](images/level11/01.png)

Doğru eşleme: `A-M` → `N-Z` ve `N-Z` → `A-M` (küçük harfler için de aynısı):

```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

![Ekran görüntüsü](images/level11/02.png)

Çıktıda bir sonraki seviyenin şifresini elde ediyoruz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-12-13"></a>

## Level 12 → Level 13: Defalarca Sıkıştırılmış Hexdump

#### Bağlantı
```bash
ssh bandit12@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit12_şifresi>
```

#### Hedef
Şifre, birden çok kez sıkıştırılmış bir dosyanın **hexdump**'ı olan `data.txt` içinde. Dosyayı katman katman açıp gerçek içeriğe ulaşmamız gerekiyor.

#### Çözüm
Ev dizininde yazma iznimiz olmadığı için `/tmp` altında çalışma klasörü oluşturup dosyayı oraya kopyalıyoruz. Hexdump'ı `xxd -r` ile tekrar ikili dosyaya çeviriyor, `file` ile türünü kontrol ediyoruz:

```bash
mkdir /tmp/file1
cp data.txt /tmp/file1/
cd /tmp/file1
xxd -r data.txt data.bin
file data.bin        # gzip compressed data
```

![Ekran görüntüsü](images/level12/01.png)

Bundan sonraki mantık hep aynı: **`file` ile türe bak → uygun uzantıyı ver → aç → tekrar `file`**.

```bash
mv data.bin data.gz && gzip -d data.gz
file data            # bzip2 compressed data
mv data data.bz2 && bzip2 -d data.bz2
```

![Ekran görüntüsü](images/level12/02.png)

Tar arşivi çıktığında `tar -xf` ile açıyoruz:

```bash
mv data5.bin data5.tar
tar -xf data5.tar
ls -la
file data6.bin       # bzip2 compressed data
```

![Ekran görüntüsü](images/level12/03.png)

Aynı işlemleri sürdürerek `data8.bin` dosyasına ulaşıyoruz:

![Ekran görüntüsü](images/level12/04.png)

```bash
mv data8.bin data8.gz
gzip -d data8.gz
file data8           # ASCII text
cat data8
```

![Ekran görüntüsü](images/level12/05.png)

Çıktıda bir sonraki seviyenin şifresini elde ediyoruz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-13-14"></a>

## Level 13 → Level 14: SSH Özel Anahtarı ile Giriş

#### Bağlantı
```bash
ssh bandit13@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit13_şifresi>
```

#### Hedef
Bu seviyede şifre aramıyoruz; ev dizinindeki `sshkey.private` adlı **özel anahtar** ile doğrudan `bandit14` kullanıcısına giriş yapmamız gerekiyor.

#### Çözüm
Sunucu içinden `localhost`'a SSH denemesi kaynak tasarrufu için engellenmiş:

![Ekran görüntüsü](images/level13/01.png)

Dosyanın izinlerini inceliyoruz; `sshkey.private` dosyasının sahibi `bandit14`, ancak `bandit13` grubu olarak okuma iznimiz var:

```bash
ls -la
```

![Ekran görüntüsü](images/level13/02.png)

Anahtarın içeriğini görüntülüyoruz:

```bash
cat sshkey.private
```

![Özel anahtar](images/level13/03.png)

Anahtarı kendi bilgisayarımıza bir dosya olarak kaydedip `-i` parametresiyle `bandit14`'e bağlanıyoruz:

```bash
ssh -i "C:\Users\<kullanıcı>\Desktop\sshkey.private" -p 2220 bandit14@bandit.labs.overthewire.org
```

![Ekran görüntüsü](images/level13/04.png)

> 💡 Linux/macOS'ta anahtar dosyasına `chmod 600 sshkey.private` ile izin vermek gerekir; aksi hâlde SSH "izinler çok açık" diyerek anahtarı reddeder.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-14-15"></a>

## Level 14 → Level 15: Şifreyi Porta Göndermek

#### Bağlantı
Level 13'te elde ettiğimiz özel anahtarla `bandit14` olarak giriş yapıyoruz.

#### Hedef
Mevcut seviyenin şifresini `localhost` üzerindeki **30000** numaralı porta göndererek bir sonraki şifreyi almak.

#### Çözüm
`bandit14` olarak giriş yaptıktan sonra mevcut şifremizi her zamanki yerinden okuyoruz:

```bash
cat /etc/bandit_pass/bandit14
```

![Ekran görüntüsü](images/level14/01.png)

`nc` (netcat) ile porta bağlanıp şifreyi yapıştırıyoruz:

```bash
nc localhost 30000
```

![Ekran görüntüsü](images/level14/02.png)

Sunucu `Correct!` yanıtıyla birlikte bir sonraki seviyenin şifresini döndürüyor.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-15-16"></a>

## Level 15 → Level 16: SSL/TLS ile Şifre Göndermek

#### Bağlantı
```bash
ssh bandit15@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit15_şifresi>
```

#### Hedef
Mevcut şifreyi `localhost:30001`'e göndermek. Önceki seviyeden farkı, bu portun düz metin yerine **SSL/TLS** ile şifreli haberleşmesi.

#### Çözüm
`nc` şifreli bağlantı kuramadığı için `openssl s_client` kullanıyoruz:

```bash
openssl s_client -connect localhost:30001 -ign_eof
```

![Ekran görüntüsü](images/level15/01.png)

Bağlantı kurulunca sertifika bilgileri ekrana geliyor; şifreyi yazdığımızda sunucu `Correct!` diyerek bir sonraki şifreyi gönderiyor.

`-ign_eof` parametresi olmadan `openssl`, girdi bittiği anda bağlantıyı kapatır ve cevabı göremeden çıkarız.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-16-17"></a>

## Level 16 → Level 17: Port Tarama ve SSL Servisi Bulma

#### Bağlantı
```bash
ssh bandit16@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit16_şifresi>
```

#### Hedef
Mevcut şifreyi `localhost` üzerinde **31000–32000** aralığındaki bir porta göndermek. Hangi portun doğru olduğu söylenmiyor; yalnızca birkaçı açık, sadece biri SSL konuşuyor ve sadece biri doğru cevabı veriyor.

#### Çözüm
Önce açık portları buluyoruz:

```bash
nmap -p 31000-32000 localhost
```

![Ekran görüntüsü](images/level16/01.png)

Beş açık port var. Hangi servislerin çalıştığını görmek için servis tespiti (`-sV`) yapıyoruz:

```bash
nmap -sV -p 31046,31518,31691,31790,31960 localhost
```

![Ekran görüntüsü](images/level16/02.png)

Portların çoğu `echo` servisi (gönderdiğimizi geri yolluyor). `31518` SSL kullanıyor ama o da echo. Geriye **31790** kalıyor:

```bash
openssl s_client -connect localhost:31790 -quiet
```

![Ekran görüntüsü](images/level16/03.png)

Şifreyi gönderince sunucu bize bir **RSA özel anahtarı** veriyor. Anahtarı `/tmp` altında bir dosyaya kaydediyoruz. SSH, izinleri fazla açık anahtarları kabul etmediği için `chmod 600` uyguluyoruz:

```bash
mkdir /tmp/file15 && cd /tmp/file15
nano sshkey.private
chmod 600 sshkey.private
```

![Ekran görüntüsü](images/level16/04.png)

Anahtarla `bandit17`'ye giriyor ve şifresini not alıyoruz:

```bash
ssh -i sshkey.private bandit17@localhost -p 2220
cat /etc/bandit_pass/bandit17
```

![Ekran görüntüsü](images/level16/05.png)

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-17-18"></a>

## Level 17 → Level 18: İki Dosya Arasındaki Fark

#### Bağlantı
```bash
ssh -i sshkey.private bandit17@localhost -p 2220
```

#### Hedef
Ev dizininde `passwords.old` ve `passwords.new` var. Şifre, `passwords.new` dosyasında **değişen tek satır**.

#### Çözüm
```bash
ls
diff passwords.old passwords.new
```

![Ekran görüntüsü](images/level17/01.png)

Çıktıdaki `42c42` ifadesi 42. satırın değiştiğini gösterir. `<` ile başlayan satır eski dosyadan, `>` ile başlayan satır yeni dosyadan gelir. Aradığımız şifre `>` ile başlayan satır.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-18-19"></a>

## Level 18 → Level 19: Bizi Atan .bashrc

#### Hedef
Şifre ev dizinindeki `readme` dosyasında. Ancak `.bashrc` değiştirilmiş ve SSH ile giriş yaptığımız anda bizi sistemden atıyor.

#### Çözüm
Şifreyi doğru girmemize rağmen `Byebye !` mesajıyla bağlantı kapanıyor. Sebebi, `.bashrc` dosyasının her etkileşimli kabuk açılışında çalışması:

![Ekran görüntüsü](images/level18/01.png)

Bunu aşmak için çalıştırmak istediğimiz komutu doğrudan `ssh` komutunun sonuna yazıyoruz. Böylece SSH etkileşimli kabuk açmadan komutu çalıştırıp çıktıyı gösteriyor; `.bashrc` bizi atmaya fırsat bulamıyor:

```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme
```

![Ekran görüntüsü](images/level18/02.png)

Çıktıda bir sonraki seviyenin şifresini elde ediyoruz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-19-20"></a>

## Level 19 → Level 20: setuid İkili Dosya

#### Bağlantı
```bash
ssh bandit19@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit19_şifresi>
```

#### Hedef
Ev dizininde **setuid** yetkili bir program var. Nasıl kullanıldığını öğrenip bir sonraki kullanıcının şifresini `/etc/bandit_pass` altından okumak.

#### Çözüm
İzinlerdeki `s` harfi setuid bitinin açık olduğunu gösterir. Dosyanın sahibi `bandit20` olduğu için program çalıştırıldığında **bizim değil `bandit20`'nin yetkisiyle** çalışır:

```bash
ls -l
./bandit20-do
./bandit20-do id
```

![Ekran görüntüsü](images/level19/01.png)

`id` çıktısındaki `euid=11020(bandit20)` ifadesi, komutun gerçekten `bandit20` olarak çalıştığını doğruluyor. Bu yetkiyle şifre dosyasını okuyoruz:

```bash
./bandit20-do cat /etc/bandit_pass/bandit20
```

![Ekran görüntüsü](images/level19/02.png)

Çıktıda bir sonraki seviyenin şifresini elde ediyoruz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-20-21"></a>

## Level 20 → Level 21: suconnect ve Netcat Dinleyici

#### Bağlantı
```bash
ssh bandit20@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit20_şifresi>
```

#### Hedef
`suconnect` adlı setuid program verilen porta bağlanıyor, karşıdan gelen metni `bandit20` şifresiyle karşılaştırıyor; doğruysa bir sonraki şifreyi geri gönderiyor.

#### Çözüm
Plan: Bir dinleyici açıp şifremizi o porta vermek, sonra `suconnect`'i aynı porta bağlamak.

Netcat ile 44444 portunu dinliyor, şifreyi bu porta yazıyor ve işlemi `&` ile arka plana alıyoruz. Ardından `suconnect`'i aynı porta bağlıyoruz:

```bash
echo <bandit20_şifresi> | nc -lvp 44444 &
./suconnect 44444
```

![Ekran görüntüsü](images/level20/01.png)

`suconnect` şifreyi okuyup `Password matches` diyor ve bir sonraki seviyenin şifresini dinleyiciye gönderiyor.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-21-22"></a>

## Level 21 → Level 22: Cron Görevi İnceleme

#### Bağlantı
```bash
ssh bandit21@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit21_şifresi>
```

#### Hedef
Sistemde **cron** ile düzenli çalışan bir program var. `/etc/cron.d/` altındaki yapılandırmaya bakıp ne yaptığını anlamak.

#### Çözüm
Cron dizinini listeliyor, `bandit22` görevini ve çağırdığı scripti okuyoruz:

```bash
ls /etc/cron.d/
cat /etc/cron.d/cronjob_bandit22
cat /usr/bin/cronjob_bandit22.sh
```

![Ekran görüntüsü](images/level21/01.png)

Script, `bandit22`'nin şifresini `/tmp` altında sabit isimli bir dosyaya kopyalıyor ve dosyayı herkesin okuyabileceği şekilde (`chmod 644`) ayarlıyor. Dosyayı doğrudan okumamız yeterli:

```bash
cat /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
```

![Ekran görüntüsü](images/level21/02.png)

Çıktıda bir sonraki seviyenin şifresini elde ediyoruz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-22-23"></a>

## Level 22 → Level 23: Cron + md5 ile Üretilen Dosya Adı

#### Bağlantı
```bash
ssh bandit22@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit22_şifresi>
```

#### Hedef
Yine cron ile çalışan bir görev var; ancak bu kez hedef dosyanın adı sabit değil.

#### Çözüm
```bash
cat /usr/bin/cronjob_bandit23.sh
```

![Ekran görüntüsü](images/level22/01.png)

Script şunu yapıyor: `whoami` ile çalışan kullanıcının adını alıyor, `I am user <kullanıcı>` metnini `md5sum` ile hash'liyor ve şifreyi `/tmp/<hash>` dosyasına yazıyor.

Script `bandit23` olarak çalıştığı için aynı hesabı `bandit23` için elle yapıp dosya adını buluyoruz:

```bash
echo I am user bandit23 | md5sum | cut -d ' ' -f 1
cat /tmp/8ca319486bfbbc3663ea0fbe81326349
```

![Ekran görüntüsü](images/level22/02.png)

Çıktıda bir sonraki seviyenin şifresini elde ediyoruz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-23-24"></a>

## Level 23 → Level 24: Kendi Scriptimizi Cron'a Çalıştırtmak

#### Bağlantı
```bash
ssh bandit23@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit23_şifresi>
```

#### Hedef
Cron, `bandit24` yetkisiyle belirli bir dizindeki scriptleri çalıştırıyor. Buradan bandit24 şifresini elde etmek.

#### Çözüm
```bash
cat /usr/bin/cronjob_bandit24.sh
```

![Ekran görüntüsü](images/level23/01.png)

Script `/var/spool/bandit24/foo` dizinindeki tüm dosyaları `bandit24` olarak çalıştırıp siliyor. Yani buraya kendi scriptimizi koyarsak **bandit24 yetkisiyle** çalışacak.

`bandit24`'ün şifresini okuyup herkesin erişebildiği bir dosyaya yazan küçük bir script hazırlıyoruz:

```bash
mkdir -p /tmp/z && cd /tmp/z
nano solve.sh
```

```bash
#!/bin/bash
cat /etc/bandit_pass/bandit24 > /tmp/z/pass.txt
```

Scriptin çalıştırılabilir olması ve `bandit24`'ün çıktı dosyasına yazabilmesi için izinleri açıyoruz, sonra `foo` dizinine kopyalayıp cron'un çalışmasını bekliyoruz:

```bash
chmod +x solve.sh
touch pass.txt && chmod 666 pass.txt
cp solve.sh /var/spool/bandit24/foo/
sleep 70; cat pass.txt
```

![Ekran görüntüsü](images/level23/02.png)

`pass.txt` dosyasında bir sonraki seviyenin şifresini buluyoruz.

> 💡 Çalışma klasörüne de `chmod 777 /tmp/z` vermek gerekebilir; aksi hâlde bandit24 dosyayı oluşturamaz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-24-25"></a>

## Level 24 → Level 25: 4 Haneli PIN Brute-Force

#### Bağlantı
```bash
ssh bandit24@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit24_şifresi>
```

#### Hedef
`30002` portundaki servis, `bandit24` şifresiyle birlikte **0000–9999** arasında 4 haneli bir PIN istiyor. Doğru kombinasyon gönderildiğinde `bandit25` şifresini veriyor.

#### Çözüm
10.000 kombinasyonu elle denemek yerine `for` döngüsüyle hepsini üretip netcat üzerinden tek bağlantıda gönderiyoruz. `Wrong` içeren yanıtları `grep -v` ile eliyoruz:

```bash
mkdir -p /tmp/b && cd /tmp/b
for i in {0000..9999}; do echo "<bandit24_şifresi> $i"; done | nc localhost 30002 | grep -v Wrong
```

![Ekran görüntüsü](images/level24/01.png)

Geriye kalan `Correct!` satırının ardından bandit25 şifresi geliyor.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-25-26"></a>

## Level 25 → Level 26: more → vi → Kabuktan Kaçış

#### Bağlantı
```bash
ssh bandit25@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit25_şifresi>
```

#### Hedef
`bandit26`'ya geçmek. Bu kullanıcının kabuğu `/bin/bash` değil, `/usr/bin/showtext` adlı bir script. Script `text.txt` dosyasını `more` ile gösterip oturumu hemen kapatıyor; normal bir komut satırına erişemiyoruz.

#### Çözüm
`bandit25`'in ev dizininde `bandit26`'ya giriş için bir özel anahtar var:

```bash
ls
ssh -i bandit26.sshkey bandit26@localhost -p 2220
```

**Püf noktası:** `more`, göstereceği metin ekrana sığmadığında hemen çıkmaz, `--More--` diyerek bekler. Bunu tetiklemek için **terminal penceresini yalnızca birkaç satır yüksekliğe kadar küçültüyoruz** ve öyle bağlanıyoruz.

![Ekran görüntüsü](images/level25/01.png)

`--More--` görününce `v` tuşuna basıyoruz; dosya **vi** editöründe açılıyor. vi'nin komut satırına önce kabuğu bash olarak ayarlıyoruz:

```
:set shell=/bin/bash
```

![Ekran görüntüsü](images/level25/02.png)

Ardından bu kabuğu başlatıyoruz:

```
:shell
```

![Ekran görüntüsü](images/level25/03.png)

Artık `bandit26` olarak gerçek bir bash kabuğundayız:

```bash
cat /etc/bandit_pass/bandit26
```

![Ekran görüntüsü](images/level25/04.png)

> Doğrudan `:shell` yazsaydık vi, kullanıcının varsayılan kabuğunu (`showtext`) kullanacağı için tekrar `more`'a dönerdik. Bu yüzden önce kabuğu `/bin/bash` yapmak zorundaydık.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-26-27"></a>

## Level 26 → Level 27: bandit27-do ile Şifre Okuma

#### Hedef
`bandit26` kabuğundayken (bir önceki seviyedeki vi kaçışıyla) bir sonraki şifreyi almak.

#### Çözüm
Ev dizininde sahibi `bandit27` olan setuid bir program (`bandit27-do`) var. Kendisine verilen komutu `bandit27` yetkisiyle çalıştırıyor. Tek komutla şifre dosyasını okutuyoruz:

```bash
./bandit27-do cat /etc/bandit_pass/bandit27
```

![Ekran görüntüsü](images/level26/01.png)

Çıktıda bir sonraki seviyenin şifresini elde ediyoruz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-27-28"></a>

## Level 27 → Level 28: Git Deposunu Klonlamak

#### Bağlantı
```bash
ssh bandit27@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit27_şifresi>
```

#### Hedef
Şifre bir git deposunda: `ssh://bandit27-git@localhost/home/bandit27-git/repo` (port 2220). `bandit27-git` kullanıcısının şifresi `bandit27` ile aynı.

#### Çözüm
Ev dizininde yazma iznimiz olmadığı için `/tmp` altında bir klasör açıp depoyu oraya klonluyoruz (şifre sorulunca bandit27 şifresini giriyoruz):

```bash
mkdir /tmp/g && cd /tmp/g
git clone ssh://bandit27-git@localhost:2220/home/bandit27-git/repo
cat repo/README
```

![Ekran görüntüsü](images/level27/01.png)

README dosyasında bir sonraki seviyenin şifresini buluyoruz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-28-29"></a>

## Level 28 → Level 29: Git Geçmişinde Sızan Şifre

#### Bağlantı
```bash
ssh bandit28@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit28_şifresi>
```

#### Hedef
Şifre yine bir git deposunda (`bandit28-git`, şifre bandit28 ile aynı).

#### Çözüm
Depoyu `/tmp/sena` altına klonlayıp `README.md`'yi açtığımızda şifre alanının `xxxxxxxxxx` ile gizlendiğini görüyoruz. Git tüm değişiklikleri geçmişte sakladığı için commit geçmişine bakıyoruz:

```bash
git log --oneline
```

`fix info leak` başlıklı commit dikkat çekiyor: şifre bir önceki sürümde açıktaydı ve bu commit ile gizlenmiş. Ondan önceki commit'in içeriğine bakıyoruz:

```bash
git show c086d11
```

![Ekran görüntüsü](images/level28/01.png)

Diff çıktısında `-` satırında gizlenmiş hâl, `+` satırında ise gerçek bandit29 şifresi görünüyor.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-29-30"></a>

## Level 29 → Level 30: Git Dalları

#### Bağlantı
```bash
ssh bandit29@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit29_şifresi>
```

#### Hedef
Şifre yine bir git deposunda (`bandit29-git`).

#### Çözüm
README'de gerçek şifre yerine *"production ortamında şifre yok"* anlamına gelen bir not var. Bu, şifrenin ana dalda tutulmadığını düşündürüyor. Tüm dalları listeliyoruz:

```bash
git branch -a
```

`master` dışında bir `dev` dalı var. Geliştirme dalında şifre açıkta bırakılmış olabilir:

```bash
git checkout dev && cat README.md
```

![Ekran görüntüsü](images/level29/01.png)

`dev` dalındaki README dosyasında bandit30 şifresini buluyoruz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-30-31"></a>

## Level 30 → Level 31: Git Etiketleri

#### Bağlantı
```bash
ssh bandit30@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit30_şifresi>
```

#### Hedef
Şifre yine bir git deposunda (`bandit30-git`).

#### Çözüm
README neredeyse boş (*"just an epmty file... muahaha"*). Şifre ne dallarda ne de commit geçmişinde. Git'in bir diğer özelliği olan **etiketlere (tag)** bakıyoruz:

```bash
git tag
git show secret
```

![Ekran görüntüsü](images/level30/01.png)

`secret` etiketinin içinde bandit31 şifresi gömülü.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-31-32"></a>

## Level 31 → Level 32: Uzak Depoya Push

#### Bağlantı
```bash
ssh bandit31@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit31_şifresi>
```

#### Hedef
Bu sefer depodan okumak yerine depoya bir dosya **göndermemiz** gerekiyor. README'deki yönergeye göre içeriği `May I come in?` olan `key.txt` dosyası `master` dalına push edilmeli.

#### Çözüm
Dosyayı oluşturuyoruz. Depodaki `.gitignore`, `.txt` uzantılı dosyaları engellediği için `-f` (force) ile zorla ekliyoruz, sonra commit'leyip gönderiyoruz:

```bash
echo 'May I come in?' > key.txt
git add -f key.txt
git commit -m 'key' && git push
```

![Ekran görüntüsü](images/level31/01.png)

Push sırasında sunucu doğru dosyayı gönderdiğimizi doğrulayıp `remote:` çıktısında bandit32 şifresini iletiyor.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-32-33"></a>

## Level 32 → Level 33: UPPERCASE SHELL'den Kaçış

#### Bağlantı
```bash
ssh bandit32@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit32_şifresi>
```

#### Hedef
Giriş yapınca normal komut satırı yerine yazılan her komutu **büyük harfe çeviren** bir kabuk karşılıyor. `ls` yazınca `LS` aranıyor ve bulunamıyor.

#### Çözüm
Büyük harfe çevrilmesi bir şey değiştirmeyen tek ifade, çalışan kabuğun adını tutan özel değişken `$0`. Onu çalıştırınca yeni bir `sh` kabuğu açılıyor:

```bash
$0
cat /etc/bandit_pass/bandit33
```

![Ekran görüntüsü](images/level32/01.png)

Yeni kabukta komutlar olduğu gibi çalışıyor ve bandit33 şifresini okuyoruz.

[⬆️ İçindekiler](#icindekiler)

---

<a id="level-33-34"></a>

## Level 33 → Level 34: Son Seviye 🎉

#### Bağlantı
```bash
ssh bandit33@bandit.labs.overthewire.org -p 2220
# Şifre: bir önceki seviyede elde edilen <bandit33_şifresi>
```

#### Çözüm
Ev dizinindeki `README.txt` dosyasını okuduğumuzda bir sonraki şifre yerine bir tebrik mesajı çıkıyor:

```bash
cat README.txt
```

![Ekran görüntüsü](images/level33/01.png)

Mesajda son seviyenin çözüldüğü ve şu an oynanacak başka seviye olmadığı yazıyor. **OverTheWire Bandit tamamlandı!** 🏁

[⬆️ İçindekiler](#icindekiler)

---

## 👤 Yazar

**zsenat** — [GitHub](https://github.com/zsenat)
