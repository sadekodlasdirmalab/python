# Material - Fayllarla işləmək, JSON və CSV

> ### [TAPŞIRIQLAR ➔](./tapsiriqlar.md)

## Mövzular

* [1. Fayllarla niyə işləyirik](#1-fayllarla-niyə-işləyirik)
* [2. open() və rejimlər](#2-open-və-rejimlər)
* [3. Fayla yazmaq](#3-fayla-yazmaq)
* [4. Fayldan oxumaq](#4-fayldan-oxumaq)
* [5. with və context manager](#5-with-və-context-manager)
* [6. Binary fayllar (rb, wb), bytes və bytearray](#6-binary-fayllar-rb-wb-bytes-və-bytearray)
* [7. pathlib və os ilə fayl yolları](#7-pathlib-və-os-ilə-fayl-yolları)
* [8. FileNotFoundError və fayl xətalarını idarə etmək](#8-filenotfounderror-və-fayl-xətalarını-idarə-etmək)
* [9. JSON formatı](#9-json-formatı)
* [10. CSV formatı](#10-csv-formatı)
* [Ümumi](#14-xülasə)

---

## 1. Fayllarla niyə işləyirik

Məlumatları daimi olaraq yaddaşda saxlamaq və sonradan həmin fayllarla işləmək istəyiriksə biz faylların python-da necə açılıb faylları oxumağı yaxud dəyişməyi, silməyi öyrənirik

Aşağıdakı nümunədə məlumat heç vaxt yaddaşda qalmayacaq, proqram söndükdən sonra məlumatımız itəcək.

```python
telebeler = ["Elnur", "Aysel"]
telebeler.append("Vüqar")
# proqramı bağlayırıq → "Vüqar" itdi
```

Məlumatın proqram bağlandıqdan sonra da qalması üçün onu **fayla yazmaq** lazımdır. Faylda məlumat saxlamaq nəyə lazımdır/ Məs. Yazı editləyən proqramlarda sənədi yadda saxlayırıq, oyunun yadda saxlanması, şəkil editləmə proqramları, tənzimləmələr, qeydlər, hesabatlar və s.

Əgər biz fayllarla işləmiriksə onda məlumatlar sadəcə RAM-da qalır. RAM müvəqqəti databazadır, lazım olanda işləyir, lazım olmayanda məlumatları silir. Fayllər isə cihazların daimi yaddaşında qalır ona görə itmir.

Bu dərsdə dörd əsas fayl tipinə baxacıq

| Mövzu                          | Nə üçündür?                                                       |
| :------------------------------ | :--------------------------------------------------------------------- |
| Mətn faylları (.txt)          | sadə mətn yazıb oxumaq                                              |
| **Binary fayllar (.bin)** | bayt səviyyəsində məlumat (`bytes`, `bytearray`) oxuyub yazmaq |
| **JSON (.json)**          | dictionary və list kimi strukturlu məlumatı saxlamaq                |
| **CSV (.csv)**            | cədvəl məlumatını saxlamaq (Excel ilə açılır)                 |

---

## 2. open() və rejimlər

Faylları python-da açmaq üçün əvvəl bu funksiyadan istifadə olunur:

```python
fayl = open("melumat.txt", "w", encoding="utf-8")
```

`open()` **fayl obyekti** qaytarır, biz onu `fayl` dəyişənində saxlayırıq və onun üzərindən yazıb oxuyuruq. Faylla işimiz bitəndə `f.close()` ilə mütləq faylı bağlamalıyıq yoxsa yaddaşda artıq yer tutacaq və böyük həcmli faylarda problem RAM-da problem yaradır.

Üç əsas parametr:

```python
open(cığır, açma forması, encoding="utf-8")
```

### Rejimlər

| Rejim   | Mənası                                         | Fayl yoxdursa         | Fayl varsa                                                |
| :------ | :----------------------------------------------- | :-------------------- | :-------------------------------------------------------- |
| `"r"` | **read**, faylı açıb oxumaq             | `FileNotFoundError` | məlumat əldə olunur                                    |
| `"w"` | **write**, faylı editləmək              | yaradır              | ⚠️**içində hərşeyi silib** üstünə yazır |
| `"a"` | **append**, faylın axırına əlavə edir | yaradır              | mövcud məzmunun**sonuna** yazır                  |
| `"x"` | yalnız**yeni** fayl yaratmaq              | yaradır              | `FileExistsError`                                       |

`rejim` yazılmasa, `"r"` olur (default olaraq).

Rejimin yanına `"b"` yazsaq (`"rb"`, `"wb"`, `"ab"`), fayl mətn kimi yox, **binary** (bayt ardıcıllığı kimi — şəkil, PDF, səs faylı və s.) açılır

### encoding="utf-8"

`ə`, `ı`, `ş`, `ğ` kimi Azərbaycan hərfləri düzgün saxlansın deyə mətn fayllarında həmişə `encoding="utf-8"` yazın. Bəzi sistemlərdə (xüsusilə Windows-da) default encoding fərqli ola bilər və bəzi hərflər dəstəkləmir deyə problemlər yaradır.

---

## 3. Faylı dəyişdirmək (üstünə yazmaq)

### `.write()`

```python
f = open("melumat.txt", "w", encoding="utf-8")
f.write("Salam\n")
f.write("Dünya\n")
f.close()
```

Fayl `melutmat.txt` yaranır və içində iki sətir olur:

```text
Salam
Dünya
```

### Nəzərə alınmalı qaydalar

**1. `.write()` yeni sətir əlavə etmir.** `\n`-i özümüz yazmalıyıq:

```python
f.write("a")
f.write("b")
# fayl: ab    (bir sətirdə)
```

**2. Yalnız string yazır.** Ədəd yazmaq olmur:

```python
f.write(20)
# TypeError: write() argument must be str, not int

f.write(str(20))        # ✅
f.write(f"Yaş: {20}\n") # ✅ f-string (Dərs 3)
```

**3. Nə qədər simvol yazdığını qaytarır:**

```python
n = f.write("Salam\n")
print(n)    # 6   (5 hərf + \n)
```

### Bir neçə sətri birdən yazmaq

```python
sozler = ["Bakı", "Gəncə", "Şəki"]

f = open("seherler.txt", "w", encoding="utf-8")
for seher in sozler:
    f.write(seher + "\n")
f.close()
```

`.writelines()` list-i yazır, amma `\n`-i özü əlavə etmir:

```python
f.writelines([s + "\n" for s in sozler])
```

### `"w"` əgər write çağırıb heçnə verməsək içindəki məlumatlar silinir

```python
f = open("seherler.txt", "w", encoding="utf-8")   # fayl artıq boşdur!
f.close()
```

### `"a"`: sona əlavə etmək

Köhnə məzmunu saxlamaq istəyiriksə `"a"` işlədirik. a  append-in qısaltmasıdır. Yəni məlumat özündən sonraya əlavə olunur əvvəlki məlumat silinmir

```python
f = open("seherler.txt", "a", encoding="utf-8")
f.write("Sumqayıt\n")
f.close()
```

Nəticə: `Bakı`, `Gəncə`, `Şəki`, `Sumqayıt`. Əvvəlki məzmun yerindədir.

|                           | `"w"`                           | `"a"`                            |
| :------------------------ | :-------------------------------- | :--------------------------------- |
| **Köhnə məzmun** | silinir                           | saxlanılır                       |
| **Yeni mətn**      | əvvəldən                       | sondan                             |
| **Nə vaxt?**       | faylı**yenidən yaratmaq** | **log, qeyd** əlavə etmək |

### `print(..., file=f)`

`print` də fayla yaza bilir və `\n`-i özü əlavə edir:

```python
print("Salam", file=f)
print("Yaş:", 20, file=f)    # ədəd də olar, str() lazım deyil
```

---

## 4. Fayldan oxumaq

### `.read()`: hamısını bir string kimi

```python
f = open("seherler.txt", "r", encoding="utf-8")
metn = f.read()
f.close()

print(metn)
```

```text
Bakı
Gəncə
Şəki
Sumqayıt

```

`repr()` funksiyası raw şəklində (məlumatı) olduğu kimi qaytarır (!ancaq qaytarır göstərmək üçün yenədə print kimi funksiya lazımdır)

Axırda boş sətir görünür, çünki fayldakı sonuncu `\n` və `print`-in öz `\n`-i yan-yana gəlir. `repr()` ilə baxsaq görünür:

```python
print(repr(metn))    # 'Bakı\nGəncə\nŞəki\nSumqayıt\n'
```

`.read(5)` yalnız ilk 5 simvolu oxuyur.

### `.readline()`: ancaq bir sətir əldə edir

```python
f = open("seherler.txt", "r", encoding="utf-8")
print(repr(f.readline()))    # 'Bakı\n'
print(repr(f.readline()))    # 'Gəncə\n'
f.close()
```

Hər çağırışda **növbəti** sətri qaytarır. Sətrin sonundakı `\n` də gəlir. Fayl bitəndə boş string `''` qaytarır.

### `.readlines()`: sətirlərin list-ini qaytarır

```python
f = open("seherler.txt", "r", encoding="utf-8")
siyahi = f.readlines()
f.close()

print(siyahi)    # ['Bakı\n', 'Gəncə\n', 'Şəki\n', 'Sumqayıt\n']
```

### Dövrlə oxumaq (ən çox istifadə olunan)

Fayl obyektini birbaşa `for` ilə oxumaq olur

```python
f = open("seherler.txt", "r", encoding="utf-8")
for setir in f:
    print(setir.strip())      # \n-i silirik
f.close()
```

Comprehension ilə:

```python
f = open("seherler.txt", "r", encoding="utf-8")
seherler = [setir.strip() for setir in f]
f.close()
print(seherler)    # ['Bakı', 'Gəncə', 'Şəki', 'Sumqayıt']
```

Bu üsul böyük fayllarda da yaxşıdır, çünki bütün faylı RAM-da saxlamır

| Metod              | Nə qaytarır?                 |
| :----------------- | :----------------------------- |
| `.read()`        | bütün məzmun, bir string    |
| `.readline()`    | növbəti sətir (`\n` ilə) |
| `.readlines()`   | bütün sətirlər, list       |
| `for setir in f` | sətirləri bir-bir            |

---

## 5. with və context manager

### Problem: `.close()` unudula bilər

```python
f = open("seherler.txt", "w", encoding="utf-8")
f.write("Bakı\n")
x = 10 / 0          # ZeroDivisionError, proqram burada dayanır
f.close()           # ← heç vaxt işləmir!
```

Fayl bağlanmasa:

* yazılan məlumat yaddaşa vurulmaya bilər, proqram sönür problemə görə və fayl RAM-da ilişib qalır
* fayl başqa proqramlarda açılmaya bilər
* açıq fayllar yığılıb cihazımızı sürətini aşağı salır

### `with` istifadə edəndə close yazmasaqda olar

```python
with open("seherler.txt", "w", encoding="utf-8") as f:
    f.write("Bakı\n")
    f.write("Gəncə\n")
```

`with` blokdan çıxan kimi faylı **avtomatik bağlayır**, hətta blokun içində xəta olsa belə.

Yazılışı:

```python
with open(yol, rejim, encoding="utf-8") as f:
    # f-in yerinə başqa sözdə yaza bilərik
```

`as f` açılan fayl obyektini `f` adlandırır.

```python
with open("seherler.txt", "r", encoding="utf-8") as f:
    metn = f.read()

print(metn) # global scope
print(f.closed)    # True   (fayl bağlıdır)
```

### Bu cürə açılan sistemə Context manager deyilir yəni,

**Context manager** `with` ilə istifadə olunur və **girişi, çıxışı** özü edir.

* Girişdə: faylı aç.
* Çıxışda: faylı bağla (xəta olsa da).

Fayllardan əlavə databaza ilə, excel faylları ilə, şəkillər bin ilə və s. hər cürə fayl tipləri ilə işləmək mümkündür

### Nümunələr

```python
# Oxumaq
with open("seherler.txt", "r", encoding="utf-8") as f:
    for setir in f:
        print(setir.strip())

# Əlavə etmək
with open("seherler.txt", "a", encoding="utf-8") as f:
    f.write("Lənkəran\n")
```

Bir `with`-də iki fayl açmaq olur (kopyalama):

```python
with open("a.txt", "r", encoding="utf-8") as menbe, open("b.txt", "w", encoding="utf-8") as yeni_fayl:
    for setir in menbe:
       yeni_fayl.write(setir.upper())
```

---

## 6. Binary fayllar (`rb`, `wb`), `bytes` və `bytearray`

<pre class="vditor-reset" placeholder="" contenteditable="true" spellcheck="false"><p data-block="0"><img src="https://www.conceptdraw.com/How-To-Guide/picture/3-circles-venn-diagram.png" alt="Alt text description"/></p></pre>

Bütün fayllar mətn deyil: şəkillər (`.png`, `.jpg`), `.pdf`, `.zip`, səs və ya video faylları kompüterdə **bayt ardıcıllığı** (`0`–`255` arası ədədlər) kimi saxlanılır. Onları oxumaq və yazmaq üçün binary rejimlər işlədilir:

* **Minimum:** `00000000` = `0`
* **Maximum:** `11111111` = `128 + 64 + 32 + 16 + 8 + 4 + 2 + 1` = `255`
* `"rb"` — binary oxumaq
* `"wb"` — binary yazmaq
* `"ab"` — binary sona əlavə etmək

**Qeyd:** Binary rejimdə `encoding` parametri **yazılmır yoxsa error verəcək**

```python
open("sekil.png", "rb", encoding="utf-8")
# ValueError: binary mode doesn't take an encoding argument
```

### `bytes` (dəyişdirilə bilmir — immutable)

`bytes` stringlər kimi immutable-dır yəni dəyişdirilə bilmir. Python-da string-i bytes çevirmək `b` prefiksi qoyuruq və ya `.encode()` funksiyasında istifadə edirik:

```python
data = b"Salam"
print(type(data))          # <class 'bytes'>
print(data[0])             # 83 ('S' hərfinin ASCII kodu)

# String ↔ bytes çevrilməsi
baytlar = "Bakı".encode("utf-8")
print(baytlar)             # b'Bak\xc4\xb1'
print(baytlar.decode("utf-8"))  # Bakı
```

`data[0] = 65` → `TypeError` verəcək

### `bytearray` (dəyişdirilə bilən — mutable)

Əgər baytları oxuyub üzərində dəyişiklik etmək lazımdırsa, `bytearray` istifadə olunur:

```python
ba = bytearray(b"Salam")
ba[0] = 75                 # 75 ASCII-də 'K' hərfidir
ba.append(33)              # 33 ASCII-də '!' işarəsidir
print(ba)                  # bytearray(b'Kalam!')
print(ba.decode("utf-8"))  # Kalam!
```

| Tip           | Dəyişdirilə bilirmi? | Nümunə                |
| :------------ | :---------------------: | :---------------------- |
| `str`       |        immutable        | `"Salam"`             |
| `bytes`     |        immutable        | `b"Salam"`            |
| `bytearray` |         mutable         | `bytearray(b"Salam")` |

### Binary fayla yazmaq və oxumaq

```python
# Yazmaq ("wb")
    f.write("Salam".encode("utf-8"))

```

Qeyd: Python binary fayllar ancaq PNG, PDF, Şəkil, Video və ya ZIP kimi fayllar üçün istifadə olunur. Ancaq Hər bir faylı editləmək üçün xüsusi kitabxanalardan istifadə olunur. Yəni bu üsuldan ancaq faylı kopyalamaq yaxud oxumaq məqsədilə istifadə olunur

## Əlavə kitabxanalar:

Şəkil (.jpg, .png və s.) - `Pillow`, `OpenCV`

Video (.mp4, .mov, .avi) - `MoviePY`, `ffmpeg-python`

Audio (.mp3, .wav, .ogg) - `Pydub`, `Librosa`

PDF (.pdf) - `pypdf`, `pdfplumber`, `ReportLab`

Excel (.xlsx, .csv) - `pandas`, `numpy`, `openpyxl`

Word və ya PowerPoint - `python-docx`, `python-pptx`

Arxivlər (.zip, .tar) - `zipfile`

## 7. pathlib və OS ilə faylların cığırları

### Fayl cığırı nədir?

Hər bir faylın sistemdə məkanı olur. Həmin adlar bir-birindən slashlər ilə ayrılır və sonda faylı adı görsənir

| Növ                                    | Nümunə                            |
| :-------------------------------------- | :---------------------------------- |
| Cari qovluğa görə (relative)         | `"data/todo.json"`                |
| Yaddaş diskinin kökündən (absolute) | `"C:/Users/Elnur/data/todo.json"` |

Məs.  `open("seherler.txt")` yazanda fayl fayl cari qovluğa görə axtarılır. Fayl başqa yerdədirsə olduğumuz yerdən ya geri qayıtmalı yada qovluğun içindədisə həmin qovluq adıda yazılmalıdır.

### Windows

```python
open("C:\new\test.txt")      # ❌ \n yeni sətir, \t tab oldu (Dərs 3)
open(r"C:\new\test.txt")     # raw string
open("C:/new/test.txt")      # düz xətt Windows-da da işləyir
open("C:\\new\\test.txt")    # 
```

### `pathlib.Path` avtomatik faylın yerin tapır

```python
from pathlib import Path

p = Path("data") / "todo.json"      # / işarəsi ilə yol birləşdirmək
print(p)                             # data/todo.json
```

Yol hissələri:

```python
p = Path("data/todo.json")

print(p.name)      # todo.json    fayl adı
print(p.stem)      # todo         uzantısız ad
print(p.suffix)    # .json        uzantı
print(p.parent)    # data         üst qovluq
```

Yoxlamalar:

```python
print(p.exists())      # fayl və ya qovluq var?
print(p.is_file())     # fayldırmı?
print(p.is_dir())      # qovluqdurmu?
```

Qovluq yaratmaq:

```python
Path("data").mkdir(exist_ok=True)                     # artıq varsa xəta vermir
Path("a/b/c").mkdir(parents=True, exist_ok=True)      # iç-içə qovluqlar
```

Qısa oxu/yaz:

```python
p = Path("qeyd.txt")
p.write_text("Salam\n", encoding="utf-8")     # "w" kimi, faylı yenidən yazır
print(p.read_text(encoding="utf-8"))          # bütün məzmun
```

`Path` obyektini birbaşa `open()` və `with open()`-ə də vermək olar:

```python
with open(p, "r", encoding="utf-8") as f:
    ...
```

Qovluğun məzmunu:

```python
for element in Path(".").iterdir():           # qovluqdakı hər şey
    print(element.name)

for fayl in Path(".").glob("*.txt"):          # yalnız .txt faylları
    print(fayl)
```

Silmək və adını dəyişmək:

```python
p.rename("yeni_ad.txt")
p.unlink()           # faylı silir (geri qaytarmaq olmur!)
```

Cari və ev qovluğu:

```python
print(Path.cwd())     # proqramın işlədiyi qovluq
print(Path.home())    # istifadəçinin ev qovluğu
```

### `os` modulu

`os` köhnə və hələ də çox işlənən moduldur. `pathlib` ilə müqayisə:

| İş                | `pathlib`                | `os`                              |
| :------------------ | :------------------------- | :---------------------------------- |
| Cari qovluq         | `Path.cwd()`             | `os.getcwd()`                     |
| Mövcuddurmu        | `p.exists()`             | `os.path.exists(yol)`             |
| Yol birləşdirmək | `Path("a") / "b"`        | `os.path.join("a", "b")`          |
| Qovluq məzmunu     | `p.iterdir()`            | `os.listdir(yol)`                 |
| Qovluq yaratmaq     | `p.mkdir(exist_ok=True)` | `os.makedirs(yol, exist_ok=True)` |
| Fayl silmək        | `p.unlink()`             | `os.remove(yol)`                  |
| Adını dəyişmək | `p.rename(yeni)`         | `os.rename(köhnə, yeni)`        |

```python
import os

print(os.getcwd())
print(os.listdir("."))
print(os.path.exists("seherler.txt"))
```

Kodda həm `pathlib` həmdə `os` fayllar üçün istifadə oluna bilər. Hansı sizə rahatdısa onu seçin.

---

## 8. FileNotFoundError və fayl xətalarını idarə etmək

Olmayan faylı oxumağa çalışsaq proqram dayanır:

```python
with open("melumat.txt", "r", encoding="utf-8") as f:
    print(f.read())
# FileNotFoundError: [Errno 2] No such file or directory: 'melumat.txt'
```

Qovluq yoxdursa, **yazmaq** zamanı da eyni xəta çıxır:

```python
open("data/a.txt", "w")
# FileNotFoundError: [Errno 2] No such file or directory: 'data/a.txt'
```

### `try / except` ilə idarəetmə

Dərs 10-da öyrəndiyimiz `try / except` mexanizmini fayl əməliyyatlarına tətbiq edirik:

```python
try:
    with open("yoxdur.txt", "r", encoding="utf-8") as f:
        print(f.read())
except FileNotFoundError:
    print("Fayl tapılmadı")
except PermissionError:
    print("Fayla giriş icazəsi yoxdur")
```

### Real nümunə: fayl yoxdursa boş list

Fayl yoxdursa boş data qaytarır

```python
def yukle():
    try:
        with open("seherler.txt", "r", encoding="utf-8") as f:
            return [setir.strip() for setir in f]
    except FileNotFoundError:
        return []

seherler = yukle()
print(seherler)    # fayl yoxdursa: []
```

### `exists()` ilə yoxlamaq

```python
from pathlib import Path

p = Path("seherler.txt")

if p.exists():
    metn = p.read_text(encoding="utf-8")
else:
    metn = ""
```

Hər iki metod keçərlidir. `try / except` daha təhlükəsizdir, çünki faylın mövcudluğundan əlavə fayl icazəsi problemidə çıxa bilər

Fayl xətaları

| Xəta                  | Nə vaxt?                                                |
| :--------------------- | :------------------------------------------------------- |
| `FileNotFoundError`  | fayl və ya qovluq tapılmadı                           |
| `FileExistsError`    | fayl artıq var                                          |
| `PermissionError`    | fayla icazə yoxdur istifadəçiyə görə               |
| `IsADirectoryError`  | fayl əvəzinə qovluq açılır                         |
| `UnicodeDecodeError` | fayl UTF-8 deyil və ya binary fayl mətn kimi açılıb |

---

## 9. JSON formatı - JavaScript

JSON universal standart data formasıdır və tip olaraq stringdir

```
{
  "sifaris_id": "AZ-1042",
  "musteri": "Nigar",
  "unvan": "Bakı, Nizami küç. 15",
  "catdirilma_statusu": "yoldadır",
  "odenis_edilib": true,
  "sebet": [
    {"ad": "Qulaqlıq", "say": 1, "qiymet": 45.0},
    {"ad": "USB Kabel", "say": 2, "qiymet": 8.5}
  ]
}

```

Python-da json datasını oxumaq üçün bu kitabxanadan istifadə edə bilərik

```python
import json
```

### `dumps()` obyekti stringə və `loads()` isə stringi obyektə çevirir

```python
import json

telebe = {"ad": "Elnur", "yas": 20, "aktivdir": True, "telefon": None}

metn = json.dumps(telebe)
print(metn)
# {"ad": "Elnur", "yas": 20, "aktivdir": true, "telefon": null}
print(type(metn))    # <class 'str'>

geri = json.loads(metn)
print(geri)
# {'ad': 'Elnur', 'yas': 20, 'aktivdir': True, 'telefon': None}
print(type(geri))    # <class 'dict'>
```

`True` `true`-ya, `None` `null`-a çevrildi

json-un funksiyaları

| Funksiya              | Nə edir?                                         |
| :-------------------- | :------------------------------------------------ |
| `json.dumps(obj)`   | Python dict**JSON** çevirir               |
| `json.loads(metn)`  | JSON Python obyektinə çevirir                  |
| `json.dump(obj, f)` | Python obyektini **fayla** yazır          |
| `json.load(f)`      | **Fayldan** oxuyub Python obyekti qaytarır |

Yadda saxlamaq üçün: `s` varsa string üzərində, `s` yoxdursa fayl üzərində işləyir.

### Python və JSON tiplərinin uyğunluğu

| Python               | JSON                 |
| :------------------- | :------------------- |
| `dict`             | object `{}`        |
| `list`, `tuple`  | array `[]`         |
| `str`              | string               |
| `int`, `float`   | number               |
| `True` / `False` | `true` / `false` |
| `None`             | `null`             |

### `dump()` və `load()`: fayl ilə

```python
telebe = {"ad": "Elnur", "yas": 20, "fenler": ["Riyaziyyat", "Fizika"]}

with open("telebe.json", "w", encoding="utf-8") as f:
    json.dump(telebe, f)

with open("telebe.json", "r", encoding="utf-8") as f:
    oxunan = json.load(f)

print(oxunan)           # {'ad': 'Elnur', 'yas': 20, 'fenler': ['Riyaziyyat', 'Fizika']}
print(oxunan["ad"])     # Elnur
```

### `indent` və `ensure_ascii`

```python
telebe = {"ad": "Elnur", "seher": "Bakı"}

print(json.dumps(telebe))
# {"ad": "Elnur", "seher": "Bak\u0131"}      ← ı hərfi kodlaşdırıldı

print(json.dumps(telebe, ensure_ascii=False))
# {"ad": "Elnur", "seher": "Bakı"}

print(json.dumps(telebe, indent=4, ensure_ascii=False))
```

```json
{
    "ad": "Elnur",
    "seher": "Bakı"
}
```

| Parametr               | Nə edir?                                                                                            |
| :--------------------- | :--------------------------------------------------------------------------------------------------- |
| `indent=4`           | məlumatı 4 boşluqla səliqəli, oxunaqlı yazır                                                  |
| `ensure_ascii=False` | `ə`, `ı`, `ş` kimi hərfləri olduğu kimi saxlayır (əks halda `\u0131` kimi kodlanır) |

Fayla yazandada həmin parametrləri yazmaq olur:

```python
with open("telebe.json", "w", encoding="utf-8") as f:
    json.dump(telebe, f, indent=4, ensure_ascii=False)
```

Qeyd:

* JSON-da açarlar **həmişə string**-dir. `{1: "a"}` yazıb oxusaq açar `"1"` olur.
* **Tuple** JSON-da yoxdur, list olur.
* **Set** JSON-a yazıla bilmir:

```python
json.dumps({1, 2})
# TypeError: Object of type set is not JSON serializable

json.dumps(list({1, 2}))    # ✅ əvvəl listə çevirin
```

### `JSONDecodeError`

Fayl boşdursa və ya JSON pozulubsa:

```python
json.loads("")
# json.JSONDecodeError: Expecting value: line 1 column 1 (char 0)

json.loads("{'a': 1}")
# json.JSONDecodeError: Expecting property name enclosed in double quotes: line 1 column 2 (char 1)
```

JSON-da yalnız **qoşa dırnaq** (`"`) olur, tək dırnaq xəta verir. Əlavə olaraq vergüllə bitən sonuncu element də xətadır. Belə hallar üçün (Dərs 10):

```python
try:
    with open("telebe.json", "r", encoding="utf-8") as f:
        telebe = json.load(f)
except FileNotFoundError:
    telebe = {}
except json.JSONDecodeError as e:
    print(f"Fayl pozulub: {e}")
    telebe = {}
```

---

## 10. CSV formatı

**CSV** (Comma-Separated Values) cədvəl məlumatını **sadə mətn kimi** saxlayır: hər sətir bir sıradır, dəyərlər vergüllə ayrılır. Excel fayllar üçün yüngül alternativdir. Excel və Google Sheets ilə açılır.

`telebeler.csv`:

```csv
ad,bal,seher
Elnur,85,Bakı
Aysel,92,Gəncə
Vüqar,70,Sumqayıt
```

İlk sətir adətən **başlıqdır** (sütun adları).

### `newline=""`

CSV faylı `open()`-də həmişə `newline=""` ilə açılır. Yoxsa Windows-da sətirlər arasında boş sətir yarana bilər:

```python
open("telebeler.csv", "r", newline="", encoding="utf-8")
```

### Python `import csv` kitabaxansından istifadə olunur

### `csv.reader` CSV fayllarını oxumaq üçün

```python
import csv

with open("telebeler.csv", "r", newline="", encoding="utf-8") as f:
    reader = csv.reader(f)
    for setir in reader:
        print(setir)
```

```text
['ad', 'bal', 'seher']
['Elnur', '85', 'Bakı']
['Aysel', '92', 'Gəncə']
['Vüqar', '70', 'Sumqayıt']
```

**Qeyd:** hər dəyər **string**-dir (`'85'`). Ədəd kimi istifadə üçün `int()` lazımdır.

```python
with open("telebeler.csv", "r", newline="", encoding="utf-8") as f:
    reader = csv.reader(f)
    basliq = next(reader)           
    for ad, bal, seher in reader:      # unpacking
        print(f"{ad}: {int(bal)}")
```

### `csv.DictReader`: hər sətir dictionary kimi

Başlıq sətri açar kimi istifadə olunur. İndekslə (`setir[1]`) yox, adla (`setir["bal"]`) müraciət edirik, bu daha oxunaqlıdır:

```python
with open("telebeler.csv", "r", newline="", encoding="utf-8") as f:
    for setir in csv.DictReader(f):
        print(setir)
```

```text
{'ad': 'Elnur', 'bal': '85', 'seher': 'Bakı'}
{'ad': 'Aysel', 'bal': '92', 'seher': 'Gəncə'}
{'ad': 'Vüqar', 'bal': '70', 'seher': 'Sumqayıt'}
```

### `csv.writer`: yazmaq

```python
import csv

with open("netice.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerow(["ad", "bal", "seher"])                 # bir sətir
    writer.writerows([                                      # bir neçə sətir
        ["Elnur", 85, "Bakı"],
        ["Aysel", 92, "Gəncə"],
    ])
```

Ədədləri `str()` ilə çevirməyə ehtiyac yoxdur, `writer` özü edir. Dəyərin içində vergül olsa, dırnağa alır:

```python
writer.writerow(["Vüqar", 70, "Bakı, Binəqədi"])
# fayl:  Vüqar,70,"Bakı, Binəqədi"
```

### `csv.DictWriter`: dictionary-ləri yazmaq

```python
telebeler = [
    {"ad": "Elnur", "bal": 85},
    {"ad": "Aysel", "bal": 92},
]

with open("netice.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=["ad", "bal"])
    writer.writeheader()               # başlıq sətri
    writer.writerows(telebeler)
```

### Excel ilə açanda Azərbaycan hərfləri

Bəzən Excel `utf-8` faylı düzgün tanımır və `ə`, `ı` kimi hərflər kor

## Ümumi

* **Rejimlər:** `"r"` (oxu), `"w"` (köhnəni silib yaz), `"a"` (sona əlavə et), `"x"` (yalnız yeni fayl).
* **`with` ifadəsi:** faylı iş bitdikdən sonra (hətta xəta olsa belə) avtomatik bağlayır.
* **Binary fayllar:** `"rb"` / `"wb"` rejimləri `encoding` qəbul etmir; `bytes` dəyişdirilməz (immutable), `bytearray` isə dəyişdirilə biləndir (mutable).
* **`pathlib`:** fayl yollarını əməliyyat sistemindən asılı olmadan qurmaq və yoxlamaq üçün müasir standartdır (`Path("data") / "fayl.json"`).
* **Xəta idarəetməsi:** olmayan fayl və ya pozulmuş JSON üçün `try / except (FileNotFoundError, json.JSONDecodeError)` işlədin.
* **JSON:** strukturlu data (`dict`, `list`) üçündür; `dump/load` faylla, `dumps/loads` string-lə işləyir.
* **CSV:** cədvəl datası üçündür; `newline=""` ilə açılır, oxunan bütün dəyərlər string kimi gəlir.
