# Material - Fayllarla işləmək, JSON və CSV

## Mövzular

* [1. Fayllarla niyə işləyirik](#1-fayllarla-niyə-işləyirik)
* [2. open() və rejimlər](#2-open-və-rejimlər)
* [3. Fayla yazmaq](#3-fayla-yazmaq)
* [4. Fayldan oxumaq](#4-fayldan-oxumaq)
* [5. with və context manager](#5-with-və-context-manager)
* [6. pathlib və os ilə fayl yolları](#6-pathlib-və-os-ilə-fayl-yolları)
* [7. FileNotFoundError-u idarə etmək](#7-filenotfounderror-u-idarə-etmək)
* [8. JSON formatı](#8-json-formatı)
* [9. CSV formatı](#9-csv-formatı)
* [10. Mini nümunə: CSV-dən JSON-a](#10-mini-nümunə-csv-dən-json-a)
* [11. Mini layihə 5: JSON ilə To-do](#11-mini-layihə-5-json-ilə-to-do)
* [12. Tez-tez edilən səhvlər](#12-tez-tez-edilən-səhvlər)
* [13. Xülasə](#13-xülasə)
* [14. Özünüzü yoxlayın](#14-özünüzü-yoxlayın)

---

## 1. Fayllarla niyə işləyirik

İndiyə qədər bütün məlumatlar **yaddaşda (RAM)** idi. Proqram bağlananda hər şey yox olurdu:

```python
telebeler = ["Elnur", "Aysel"]
telebeler.append("Vüqar")
# proqramı bağlayırıq → "Vüqar" itdi
```

Məlumatın proqram bağlandıqdan sonra da qalması üçün onu **fayla yazmaq** lazımdır. Real proqramların demək olar hamısı bunu edir: oyunun yadda saxlanması, tənzimləmələr, qeydlər, hesabatlar.

**Analogiya:** RAM stolun üstündəki kağızdır, kompüteri söndürəndə yığışdırılır. Fayl isə şkafdakı qovluqdur, orada qalır.

Bu dərsdə üç şeyi öyrənirik:

| Mövzu              | Nə üçündür?                                                  |
| ------------------- | ----------------------------------------------------------------- |
| Adi mətn faylları | sadə mətn yazıb oxumaq                                         |
| **JSON**      | dictionary və list kimi strukturlu məlumatı saxlamaq (Dərs 7) |
| **CSV**       | cədvəl məlumatını saxlamaq (Excel ilə açılır)            |

---

## 2. open() və rejimlər

Fayl ilə işləmək üçün əvvəl onu **açırıq**:

```python
f = open("salam.txt", "w", encoding="utf-8")
```

`open()` **fayl obyekti** qaytarır, biz onu `f` dəyişənində saxlayırıq və onun üzərindən yazıb oxuyuruq. İş bitəndə `f.close()` ilə bağlayırıq.

Üç əsas parametr:

```python
open(fayl_yolu, rejim, encoding="utf-8")
```

### Rejimlər

| Rejim   | Mənası                              | Fayl yoxdursa         | Fayl varsa                                 |
| ------- | ------------------------------------- | --------------------- | ------------------------------------------ |
| `"r"` | **read**, oxumaq (default)      | `FileNotFoundError` | oxuyur                                     |
| `"w"` | **write**, yazmaq               | yaradır              | ⚠️**içini silib** yenidən yazır |
| `"a"` | **append**, sona əlavə etmək | yaradır              | mövcud məzmunun**sonuna** yazır   |
| `"x"` | yalnız**yeni** fayl yaratmaq   | yaradır              | `FileExistsError`                        |

`rejim` yazılmasa, `"r"` olur.

Rejimin yanına `"b"` yazsaq (`"rb"`, `"wb"`), fayl mətn kimi yox, **binar** (şəkil, PDF kimi) açılır. Bu dərsdə yalnız mətn faylları ilə işləyirik.

### encoding="utf-8"

`ə`, `ı`, `ş`, `ğ` kimi Azərbaycan hərfləri düzgün saxlansın deyə həmişə `encoding="utf-8"` yazın. Bəzi köhnə sistemlərdə (xüsusilə Windows-da) default encoding fərqli ola bilər və hərflər korlanır.

---

## 3. Fayla yazmaq

### `.write()`

```python
f = open("salam.txt", "w", encoding="utf-8")
f.write("Salam\n")
f.write("Dünya\n")
f.close()
```

Fayl `salam.txt` yaranır və içində iki sətir olur:

```
Salam
Dünya
```

### Nəzərə alınmalı qaydalar

**1. `.write()` yeni sətir əlavə etmir.** `\n`-i (Dərs 3) özümüz yazmalıyıq:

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

### ⚠️ `"w"` faylı silir!

```python
f = open("seherler.txt", "w", encoding="utf-8")   # fayl artıq boşdur!
f.close()
```

`"w"` ilə açan kimi köhnə məzmun **dərhal silinir**, hətta heç nə yazmasanız belə. Köhnə məzmunu saxlamaq istəyiriksə `"a"` işlədirik.

### `"a"`: sona əlavə etmək

```python
f = open("seherler.txt", "a", encoding="utf-8")
f.write("Sumqayıt\n")
f.close()
```

Nəticə: `Bakı`, `Gəncə`, `Şəki`, `Sumqayıt`. Əvvəlki məzmun yerindədir.

|                 | `"w"`                           | `"a"`                            |
| --------------- | --------------------------------- | ---------------------------------- |
| Köhnə məzmun | silinir                           | saxlanılır                       |
| Yeni mətn      | əvvəldən                       | sondan                             |
| Nə vaxt?       | faylı**yenidən yaratmaq** | **log, qeyd** əlavə etmək |

### `print(..., file=f)`

`print` də fayla yaza bilir, və `\n`-i özü əlavə edir:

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

```
Bakı
Gəncə
Şəki
Sumqayıt

```

Axırda boş sətir görünür, çünki fayldakı sonuncu `\n` və `print`-in öz `\n`-i yan-yana gəlir. `repr()` ilə baxsaq görünür:

```python
print(repr(metn))    # 'Bakı\nGəncə\nŞəki\nSumqayıt\n'
```

`.read(5)` yalnız ilk 5 simvolu oxuyur.

### `.readline()`: bir sətir

```python
f = open("seherler.txt", "r", encoding="utf-8")
print(repr(f.readline()))    # 'Bakı\n'
print(repr(f.readline()))    # 'Gəncə\n'
f.close()
```

Hər çağırışda **növbəti** sətri qaytarır. Sətrin sonundakı `\n` də gəlir. Fayl bitəndə boş string `''` qaytarır.

### `.readlines()`: sətirlərin list-i

```python
f = open("seherler.txt", "r", encoding="utf-8")
siyahi = f.readlines()
f.close()

print(siyahi)    # ['Bakı\n', 'Gəncə\n', 'Şəki\n', 'Sumqayıt\n']
```

### Dövrlə oxumaq (ən çox istifadə olunan)

Fayl obyektini birbaşa `for` ilə gəzmək olur (Dərs 6). Hər addımda bir sətir gəlir:

```python
f = open("seherler.txt", "r", encoding="utf-8")
for setir in f:
    print(setir.strip())      # \n-i silirik (Dərs 3)
f.close()
```

Comprehension ilə (Dərs 9):

```python
f = open("seherler.txt", "r", encoding="utf-8")
seherler = [setir.strip() for setir in f]
f.close()
print(seherler)    # ['Bakı', 'Gəncə', 'Şəki', 'Sumqayıt']
```

Bu üsul böyük fayllarda da yaxşıdır, çünki bütün faylı yaddaşa yükləmir.

### Kursor (oxuma mövqeyi)

Fayl obyekti harada olduğunu xatırlayır. Bir dəfə oxuyandan sonra kursor sonda qalır:

```python
f = open("seherler.txt", "r", encoding="utf-8")
print(len(f.read()))    # 28
print(len(f.read()))    # 0   ← artıq sonundayıq
f.seek(0)               # kursoru əvvələ qaytarırıq
print(len(f.read()))    # 28
f.close()
```

| Metod              | Nə qaytarır?                 |
| ------------------ | ------------------------------ |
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

* yazılan məlumat diskə tam çatmaya bilər (yaddaşdakı müvəqqəti yerdə qalır),
* fayl başqa proqramlarda açılmaya bilər,
* açıq fayllar yığılıb proqramı yavaşladır.

### Həll: `with`

```python
with open("seherler.txt", "w", encoding="utf-8") as f:
    f.write("Bakı\n")
    f.write("Gəncə\n")
# buradan kənarda fayl avtomatik bağlanıb
```

`with` blokdan çıxan kimi faylı **avtomatik bağlayır**, hətta blokun içində xəta olsa belə.

Yazılışı:

```python
with open(yol, rejim, encoding="utf-8") as f:
    # f ilə işləyin (4 boşluq sağa)
```

`as f` açılan fayl obyektini `f` adlandırır.

```python
with open("seherler.txt", "r", encoding="utf-8") as f:
    metn = f.read()

print(metn)
print(f.closed)    # True   (fayl bağlıdır)
```

### Context manager nədir?

**Context manager** `with` ilə istifadə olunan, **girişdə hazırlıq**, **çıxışda təmizlik** işini özü görən obyektdir.

* Girişdə: faylı aç.
* Çıxışda: faylı bağla (xəta olsa da).

**Analogiya:** otaqdan çıxanda işığı özü söndürən sensor. Siz söndürməyi unutsanız da, sensor söndürür.

Fayl yeganə nümunə deyil. Gələcəkdə verilənlər bazası bağlantıları, şəbəkə sorğuları da `with` ilə istifadə olunur. Fayl obyekti buna uyğundur, çünki girişdə və çıxışda hansı kodun işləyəcəyini özü müəyyən edir.

**Bu dərsdən sonra fayllarla həmişə `with` yazırıq.**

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
with open("a.txt", "r", encoding="utf-8") as menbe, open("b.txt", "w", encoding="utf-8") as hedef:
    for setir in menbe:
        hedef.write(setir.upper())
```

---

## 6. pathlib və os ilə fayl yolları

### Fayl yolu nədir?

`open("seherler.txt")` yazanda fayl **proqramın işlədiyi qovluqda** axtarılır (current working directory). Fayl başqa yerdədirsə, yol yazmaq lazımdır.

| Növ                | Nümunə                            | Mənası                 |
| ------------------- | ----------------------------------- | ------------------------ |
| Nisbi (relative)    | `"data/todo.json"`                | cari qovluğa görə     |
| Mütləq (absolute) | `"C:/Users/Elnur/data/todo.json"` | disk kökündən tam yol |

### ⚠️ Windows və tərs xətt

```python
open("C:\new\test.txt")      # ❌ \n yeni sətir, \t tab oldu (Dərs 3)
open(r"C:\new\test.txt")     # ✅ raw string
open("C:/new/test.txt")      # ✅ düz xətt Windows-da da işləyir
open("C:\\new\\test.txt")    # ✅
```

Ən təmiz həll: `pathlib` istifadə edin, yolu özü düzgün qurur.

### pathlib.Path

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

### Skriptin yanındakı fayl

Proqramı başqa qovluqdan işə salsaq, nisbi yol səhv yerə baxa bilər. Faylı **skriptin öz qovluğuna** görə tapmaq üçün:

```python
from pathlib import Path

QOVLUQ = Path(__file__).parent
FAYL = QOVLUQ / "todo.json"
```

`__file__` işlədilən `.py` faylının yoludur. Interaktiv rejimdə (məsələn, Jupyter-də) mövcud deyil.

### os modulu

`os` köhnə və hələ də çox işlənən modulдur. `pathlib` ilə müqayisə:

| İş                | `pathlib`                | `os`                              |
| ------------------- | -------------------------- | ----------------------------------- |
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

Yeni kodda `pathlib` seçin, çünki daha oxunaqlıdır. Başqalarının kodunda `os` görəcəksiniz, onu tanımaq lazımdır.

---

## 7. FileNotFoundError-u idarə etmək

Olmayan faylı oxumağa çalışsaq proqram dayanır:

```python
with open("yoxdur.txt", "r", encoding="utf-8") as f:
    print(f.read())
# FileNotFoundError: [Errno 2] No such file or directory: 'yoxdur.txt'
```

Qovluq yoxdursa, **yazmaq** zamanı da eyni xəta çıxır:

```python
open("yoxdur_qovluq/a.txt", "w")
# FileNotFoundError: [Errno 2] No such file or directory: 'yoxdur_qovluq/a.txt'
```

### try / except

Xətanı proqramı dayandırmadan tutmaq üçün `try/except` istifadə olunur:

```python
try:
    with open("yoxdur.txt", "r", encoding="utf-8") as f:
        print(f.read())
except FileNotFoundError:
    print("Fayl tapılmadı")
```

Necə işləyir:

1. `try` blokundakı kod icra olunur.
2. Xəta olmasa, `except` keçilir.
3. `FileNotFoundError` olsa, blokun qalanı atlanır və `except` bloku işləyir. Proqram dayanmır.

*(Bu dərsdə `try/except`-in yalnız bu mövzuya lazım olan sadə formasını istifadə edirik.)*

### Real nümunə: fayl yoxdursa boş list

Proqram ilk dəfə işləyəndə fayl hələ yoxdur. Bu normal haldır, xəta kimi yox:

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

İkisi də işləyir. `try/except` daha təhlükəsizdir, çünki fayl yoxlama ilə açma arasında silinə bilər.

### Digər tez-tez rast gəlinən xətalar

| Xəta                    | Nə vaxt?                                                  |
| ------------------------ | ---------------------------------------------------------- |
| `FileNotFoundError`    | fayl və ya qovluq tapılmadı                             |
| `FileExistsError`      | `"x"` rejimində fayl artıq var                         |
| `PermissionError`      | fayla icazə yoxdur (başqa proqramda açıqdır, qorunur) |
| `IsADirectoryError`    | fayl əvəzinə qovluq açılmağa çalışıldı          |
| `json.JSONDecodeError` | JSON faylı pozulub və ya boşdur (növbəti bölmə)     |

---

## 8. JSON formatı

Dərs 7-də gördük ki, dictionary JSON-a çox oxşayır. İndi onu fayla yazmağı və fayldan oxumağı öyrənirik. Bunun üçün `json` modulu lazımdır:

```python
import json
```

### Dörd funksiya

Adlardakı **`s`** hərfi **string** deməkdir:

| Funksiya              | Nə edir?                                           |
| --------------------- | --------------------------------------------------- |
| `json.dumps(obj)`   | Python obyektini**JSON string**-inə çevirir |
| `json.loads(metn)`  | JSON**string**-ini Python obyektinə çevirir |
| `json.dump(obj, f)` | Python obyektini**fayla** yazır              |
| `json.load(f)`      | **Fayldan** oxuyub Python obyekti qaytarır   |

Yadda saxlamaq üçün: `s` varsa string üzərində, `s` yoxdursa fayl üzərində işləyir.

### `dumps()` və `loads()`: string ilə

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

`True` `true`-ya, `None` `null`-a çevrildi (Dərs 7).

### Python və JSON tiplərinin uyğunluğu

| Python               | JSON                 |
| -------------------- | -------------------- |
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

### İki vacib parametr: `indent` və `ensure_ascii`

```python
telebe = {"ad": "Elnur", "seher": "Bakı"}

print(json.dumps(telebe))
# {"ad": "Elnur", "seher": "Bak\u0131"}      ← ı hərfi kodlaşdırıldı

print(json.dumps(telebe, ensure_ascii=False))
# {"ad": "Elnur", "seher": "Bakı"}

print(json.dumps(telebe, indent=4, ensure_ascii=False))
```

```
{
    "ad": "Elnur",
    "seher": "Bakı"
}
```

| Parametr               | Nə edir?                                                                                            |
| ---------------------- | ---------------------------------------------------------------------------------------------------- |
| `indent=4`           | məlumatı 4 boşluqla səliqəli, oxunaqlı yazır                                                  |
| `ensure_ascii=False` | `ə`, `ı`, `ş` kimi hərfləri olduğu kimi saxlayır (əks halda `\u0131` kimi kodlanır) |

Fayla yazanda ikisini də yazmaq yaxşı vərdişdir:

```python
with open("telebe.json", "w", encoding="utf-8") as f:
    json.dump(telebe, f, indent=4, ensure_ascii=False)
```

### Oxu → dəyiş → yaz

Məlumatı dəyişmək üçün əvvəl oxuyuruq, yaddaşda dəyişirik, sonra yenidən yazırıq. Eyni `with`-də həm oxuyub həm yazmaq olmaz, çünki `"r"` rejimi yazmağa icazə vermir:

```python
with open("telebe.json", "r", encoding="utf-8") as f:
    telebe = json.load(f)

telebe["yas"] += 1
telebe["fenler"].append("Tarix")

with open("telebe.json", "w", encoding="utf-8") as f:
    json.dump(telebe, f, indent=4, ensure_ascii=False)
```

### List of dictionary-lər

Real proqramlarda məlumat adətən belə saxlanılır (Dərs 9):

```python
telebeler = [
    {"ad": "Elnur", "bal": 85},
    {"ad": "Aysel", "bal": 92},
]

with open("telebeler.json", "w", encoding="utf-8") as f:
    json.dump(telebeler, f, indent=4, ensure_ascii=False)
```

### Diqqət: bəzi dəyişikliklər olur

```python
print(json.dumps({1: "a"}))    # {"1": "a"}   açar string oldu
print(json.dumps((1, 2)))      # [1, 2]       tuple list oldu
```

* JSON-da açarlar **həmişə string**-dir. `{1: "a"}` yazıb oxusaq açar `"1"` olur.
* **Tuple** JSON-da yoxdur, list olur.
* **Set** JSON-a yazıla bilmir:

```python
json.dumps({1, 2})
# TypeError: Object of type set is not JSON serializable

json.dumps(list({1, 2}))    # ✅ əvvəl listə çevirin
```

### JSONDecodeError

Fayl boşdursa və ya JSON pozulubsa:

```python
json.loads("")
# json.JSONDecodeError: Expecting value: line 1 column 1 (char 0)

json.loads("{'a': 1}")
# json.JSONDecodeError: Expecting property name enclosed in double quotes: line 1 column 2 (char 1)
```

JSON-da yalnız **qoşa dırnaq** (`"`) olur, tək dırnaq xəta verir. Əlavə olaraq vergüllə bitən sonuncu element də xətadır. Belə hallar üçün:

```python
try:
    with open("telebe.json", "r", encoding="utf-8") as f:
        telebe = json.load(f)
except FileNotFoundError:
    telebe = {}
except json.JSONDecodeError:
    print("Fayl pozulub")
    telebe = {}
```

---

## 9. CSV formatı

**CSV** (Comma-Separated Values) cədvəl məlumatını **sadə mətn kimi** saxlayır: hər sətir bir sıradır, dəyərlər vergüllə ayrılır. Excel və Google Sheets ilə açılır.

`telebeler.csv`:

```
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

### `csv.reader`: hər sətir list kimi

```python
import csv

with open("telebeler.csv", "r", newline="", encoding="utf-8") as f:
    reader = csv.reader(f)
    for setir in reader:
        print(setir)
```

```
['ad', 'bal', 'seher']
['Elnur', '85', 'Bakı']
['Aysel', '92', 'Gəncə']
['Vüqar', '70', 'Sumqayıt']
```

**Diqqət:** hər dəyər **string**-dir (`'85'`). Ədəd kimi istifadə üçün `int()` lazımdır (Dərs 2).

Başlığı keçmək üçün `next()`:

```python
with open("telebeler.csv", "r", newline="", encoding="utf-8") as f:
    reader = csv.reader(f)
    basliq = next(reader)         # ilk sətri götürür
    for ad, bal, seher in reader:     # unpacking (Dərs 7)
        print(f"{ad}: {int(bal)}")
```

### `csv.DictReader`: hər sətir dictionary kimi

Başlıq sətri açar kimi istifadə olunur. İndekslə (`setir[1]`) yox, adla (`setir["bal"]`) müraciət edirik, bu daha oxunaqlıdır:

```python
with open("telebeler.csv", "r", newline="", encoding="utf-8") as f:
    for setir in csv.DictReader(f):
        print(setir)
```

```
{'ad': 'Elnur', 'bal': '85', 'seher': 'Bakı'}
{'ad': 'Aysel', 'bal': '92', 'seher': 'Gəncə'}
{'ad': 'Vüqar', 'bal': '70', 'seher': 'Sumqayıt'}
```

List kimi yükləmək və tipləri düzəltmək (Dərs 9 ilə):

```python
with open("telebeler.csv", "r", newline="", encoding="utf-8") as f:
    telebeler = [
        {"ad": s["ad"], "bal": int(s["bal"]), "seher": s["seher"]}
        for s in csv.DictReader(f)
    ]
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

Bəzən Excel `utf-8` faylı düzgün tanımır və `ə`, `ı` kimi hərflər korlanır. Bu halda yazarkən `encoding="utf-8-sig"` istifadə edin. Bu, faylın əvvəlinə Excel-in tanıdığı gizli işarə əlavə edir.

Bəzi dil ayarlarında Excel vergül əvəzinə **nöqtəli vergül** (`;`) gözləyir. Bu halda:

```python
csv.writer(f, delimiter=";")
csv.reader(f, delimiter=";")
```

### JSON və CSV nə vaxt?

|                      | CSV                               | JSON                                                   |
| -------------------- | --------------------------------- | ------------------------------------------------------ |
| Quruluş             | düz cədvəl (sətir və sütun) | iç-içə (list, dictionary)                           |
| Tiplər              | hamısı string                   | ədəd, string, bool,`null` saxlanılır             |
| Excel ilə açılır | ✅                                | ❌                                                     |
| Nə vaxt?            | cədvəl məlumatı, hesabat      | tənzimləmələr, iç-içə məlumat, tətbiq datası |

---

## 10. Mini nümunə: CSV-dən JSON-a

Dərsin mövzularını birlikdə istifadə edək (`pathlib`, `with`, `csv`, `json`, comprehension, `sorted` + lambda, `try/except`):

```python
import csv
import json
from pathlib import Path

# 1) CSV faylı yaradaq
with open("telebeler.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerow(["ad", "bal", "seher"])
    writer.writerows([
        ["Elnur", 85, "Bakı"],
        ["Aysel", 92, "Gəncə"],
        ["Vüqar", 70, "Sumqayıt"],
        ["Leyla", 66, "Bakı"],
    ])

# 2) CSV-ni oxuyaq, tipləri düzəldək
try:
    with open("telebeler.csv", "r", newline="", encoding="utf-8") as f:
        telebeler = [
            {"ad": s["ad"], "bal": int(s["bal"]), "seher": s["seher"]}
            for s in csv.DictReader(f)
        ]
except FileNotFoundError:
    print("telebeler.csv tapılmadı")
    telebeler = []

# 3) Reytinq və orta
sirali = sorted(telebeler, key=lambda t: t["bal"], reverse=True)
orta = sum(t["bal"] for t in telebeler) / len(telebeler)

# 4) JSON-a yazaq (qovluq yoxdursa yaradırıq)
cixis = Path("data") / "reytinq.json"
cixis.parent.mkdir(exist_ok=True)

with open(cixis, "w", encoding="utf-8") as f:
    json.dump(sirali, f, indent=4, ensure_ascii=False)

print(f"{len(telebeler)} tələbə, orta bal: {orta:.1f}")
print(f"Nəticə yazıldı: {cixis}")
```

Nəticə:

```
4 tələbə, orta bal: 78.2
Nəticə yazıldı: data/reytinq.json
```

`data/reytinq.json`-un məzmunu:

```json
[
    {
        "ad": "Aysel",
        "bal": 92,
        "seher": "Gəncə"
    },
    ...
]
```

---

## 11. Mini layihə 5: JSON ilə To-do

**Praktika və ev tapşırığı:** datanı JSON faylında saxlayan konsol To-do tətbiqi yazın.

### Tələblər

Proqram işə düşəndə `todo.json` faylından tapşırıqları yükləyir, hər dəyişiklikdən sonra yenidən fayla yazır. Proqramı bağlayıb yenidən açanda tapşırıqlar yerində olmalıdır.

**Menyu:**

```
=== TO-DO ===
1 - Tapşırıqlara bax
2 - Tapşırıq əlavə et
3 - Tapşırığı bitmiş kimi işarələ
4 - Tapşırığı sil
5 - Çıxış
```

**Məlumat formatı** (`todo.json`):

```json
[
    {"id": 1, "metn": "Süd almaq", "bitib": false},
    {"id": 2, "metn": "Python ev tapşırığı", "bitib": true}
]
```

**Ekranda göstərmə:**

```
[ ] 1. Süd almaq
[x] 2. Python ev tapşırığı
```

### Məcburi qaydalar

* Fayl **yoxdursa** proqram xəta vermir, boş siyahı ilə başlayır (`FileNotFoundError`).
* Fayl **boşdursa və ya pozulubsa** proqram dayanmır, boş siyahı ilə başlayır (`json.JSONDecodeError`).
* Fayl `with` ilə açılır, `encoding="utf-8"` yazılır.
* JSON `indent=4` və `ensure_ascii=False` ilə yazılır (fayl oxunaqlı olsun, Azərbaycan hərfləri korlanmasın).
* Yeni tapşırığın `id`-si unikal olmalıdır.
* Mövcud olmayan `id` daxil edilsə `"Belə tapşırıq yoxdur"` yazılır.
* Boş mətnli tapşırıq əlavə etmək olmaz.
* Kod funksiyalara bölünməlidir (Dərs 8), funksiyalarda type hints olsun.

### Başlanğıc skeleti

```python
import json
from pathlib import Path

FAYL = Path("todo.json")


def yukle() -> list[dict]:
    """Faylı oxuyub tapşırıq siyahısını qaytarır.
    Fayl yoxdursa və ya pozulubsa boş siyahı qaytarır."""
    # TODO


def saxla(tapsiriqlar: list[dict]) -> None:
    """Siyahını fayla yazır."""
    # TODO


def goster(tapsiriqlar: list[dict]) -> None:
    # TODO


def elave_et(tapsiriqlar: list[dict], metn: str) -> None:
    # TODO


def bitir(tapsiriqlar: list[dict], id_: int) -> bool:
    """Tapşırıq tapılıb işarələnibsə True, yoxsa False qaytarır."""
    # TODO


def sil(tapsiriqlar: list[dict], id_: int) -> bool:
    # TODO


def main() -> None:
    tapsiriqlar = yukle()
    while True:
        # menyunu göstər, seçimi al, match-case ilə idarə et
        ...


main()
```

### İpuçları

* Yeni `id` üçün `len(tapsiriqlar) + 1` **işləməz**: tapşırıq silinəndən sonra `id`-lər təkrarlana bilər. Əvəzinə ən böyük `id`-ni tapıb `1` əlavə edin. Siyahı boş ola bilər, ona görə `max(..., default=0)` istifadə edin (`max()` boş list üçün xəta verir, Dərs 5).
* `bitir()` və `sil()` üçün siyahını `for` ilə gəzin (Dərs 6). `sil()`-də siyahıdan elementi **dövr içində** silməyin, əvvəl hansı elementi sileceyinizi tapın, dövrdən sonra silin.
* Menyu üçün `match-case` (Dərs 4), `input()` ilə alınan seçim string-dir, `case "1":` yazın.
* `int(input(...))` ilə `id` alanda istifadəçi hərf yazsa `ValueError` olar. `try/except ValueError` ilə tutub `"Ədəd daxil edin"` yazın.
* Hər dəyişiklikdən (`elave_et`, `bitir`, `sil`) sonra `saxla(tapsiriqlar)` çağırın.
* Testi belə edin: bir neçə tapşırıq əlavə edin, proqramı bağlayın, yenidən açın, hamısı yerindədirmi baxın. Sonra `todo.json`-u mətn redaktorunda açın və məzmunu oxunaqlıdırmı yoxlayın. Faylı bilərəkdən pozun (məsələn, bir `}` silin) və proqramın dayanmadığına əmin olun.

### Bonus (istəyə görə)

* Hər tapşırığa `prioritet` (`"yüksək"`, `"orta"`, `"aşağı"`) əlavə edin, `sorted` ilə prioritetə görə göstərin.
* Tapşırıqların mətnində axtarış (`in`, `.lower()`).
* `"Bitmişləri təmizlə"` menyusu (comprehension ilə süzmək).
* Tapşırıqları `todo.csv` faylına **export** edin (`csv.DictWriter`).
* `todo.json` faylını skriptin yanında axtarın (`Path(__file__).parent`).

---

## 12. Tez-tez edilən səhvlər

| Səhv                                                                 | Nəticə / Düzgünü                                                                                  |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `"w"` ilə açıb köhnə məzmunun qalmasını gözləmək         | fayl dərhal silinir; əlavə etmək üçün `"a"`                                                   |
| `.write()`-dan sonra `\n` yazmamaq                                | hər şey bir sətirdə birləşir                                                                     |
| `f.write(20)`                                                       | `TypeError`; `str(20)` və ya f-string                                                             |
| `f.close()` unutmaq                                                 | məlumat itə bilər;`with` istifadə edin                                                           |
| `encoding` yazmamaq                                                 | `ə`, `ı`, `ş` kimi hərflər korlana bilər; `encoding="utf-8"`                             |
| `.read()`-i ikinci dəfə çağırıb məzmun gözləmək           | boş string gəlir (kursor sondadır);`f.seek(0)`                                                    |
| Sətri oxuyub `.strip()` etməmək                                  | sondakı `\n` qalır, müqayisə uğursuz olur (`"Bakı\n" == "Bakı"` → `False`)               |
| `"C:\new\test.txt"`                                                 | `\n`, `\t` xüsusi simvol olur; `r"..."` və ya `/`                                            |
| Nisbi yolda fayl "tapılmır"                                         | proqram başqa qovluqdan işə düşüb;`Path(__file__).parent` və ya `Path.cwd()` ilə yoxlayın |
| Qovluq yoxdur, fayl yazmaq istəyirsən                               | `FileNotFoundError`; əvvəl `mkdir(parents=True, exist_ok=True)`                                  |
| `json.dump(data, f)` faylı `"r"` ilə açıb                     | `io.UnsupportedOperation: not readable`; yazmaq üçün `"w"`                                      |
| `json.dumps()` ilə `json.dump()`-ı qarışdırmaq               | `s` var: string, `s` yoxdur: fayl                                                                  |
| `json.dump(...)` nəticəsini fayl olmadan string gözləmək       | `dump` heç nə qaytarmır, string üçün `dumps`                                                 |
| JSON faylında tək dırnaq `'`, sondakı artıq vergül            | `JSONDecodeError`, JSON-da yalnız `"`                                                             |
| Boş `.json` faylını `json.load()` ilə oxumaq                  | `JSONDecodeError` (boş fayl da etibarsız JSON-dur)                                                 |
| `set`-i JSON-a yazmaq                                               | `TypeError`; əvvəl `list(...)`                                                                   |
| `{1: "a"}` yazıb oxuyandan sonra `d[1]` gözləmək              | açar `"1"` string olur                                                                              |
| CSV-dən oxunan ədədi ədəd saymaq                                 | hamısı string-dir,`int()` / `float()`                                                            |
| CSV-də `newline=""` yazmamaq                                       | Windows-da sətirlər arasında boş sətir                                                            |
| `csv.reader`-dən sonra başlıq sətrini də data kimi emal etmək | `next(reader)` ilə keçin və ya `DictReader`                                                     |
| Excel-də CSV-də hərflər korlanır                                 | `encoding="utf-8-sig"`                                                                               |
| Dövr içində listdən element silmək                               | elementlər atlanır; əvvəl tapın, sonra silin                                                      |
| `p.unlink()` ilə yanlış faylı silmək                           | geri qaytarmaq olmur, yolu çap edib yoxlayın                                                         |

---

## 13. Xülasə

* **Fayl**: məlumatı proqram bağlandıqdan sonra da saxlayır. `open(yol, rejim, encoding="utf-8")` fayl obyekti qaytarır.
* **Rejimlər**: `"r"` oxu (default), `"w"` yaz (köhnəni **silir**), `"a"` sona əlavə et, `"x"` yeni fayl.
* **Yazmaq**: `.write(str)` yeni sətir əlavə etmir, yalnız string qəbul edir. `.writelines()` və `print(..., file=f)` də olur.
* **Oxumaq**: `.read()` hamısı, `.readline()` bir sətir, `.readlines()` list, `for setir in f` sətir-sətir. Sətirlər `\n` ilə gəlir, `.strip()` edin.
* **`with`**: faylı avtomatik bağlayır, xəta olsa belə. **Context manager** girişdə hazırlıq, çıxışda təmizlik edən obyektdir. Həmişə `with open(...) as f:` yazın.
* **`pathlib.Path`**: `Path("a") / "b"`, `.exists()`, `.is_file()`, `.mkdir(exist_ok=True)`, `.name`, `.suffix`, `.parent`, `.read_text()`, `.write_text()`, `.iterdir()`, `.glob()`.
* **`os`**: köhnə analoq (`os.getcwd()`, `os.listdir()`, `os.path.exists()`, `os.path.join()`). Yeni kodda `pathlib`.
* **`FileNotFoundError`**: `try/except FileNotFoundError:` ilə tutulur. İlk işə düşmədə fayl yoxdursa, boş məlumatla başlamaq normaldır.
* **JSON**: `dumps` / `loads` string üzərində, `dump` / `load` fayl üzərində. `indent=4`, `ensure_ascii=False`. `tuple` list olur, açarlar string olur, `set` yazılmır. Pozulmuş JSON `JSONDecodeError` verir.
* **CSV**: `newline=""` ilə açılır. `csv.reader` (list), `csv.DictReader` (dictionary), `csv.writer` (`writerow`, `writerows`), `csv.DictWriter` (`writeheader`). Oxunan dəyərlər string-dir.
* **Seçim**: cədvəl və Excel üçün CSV, iç-içə və tiplərin qorunması üçün JSON.

---

## 14. Özünüzü yoxlayın

Kompüterdə yoxlamazdan əvvəl cavabı düşünün.

1. `"w"`, `"a"` və `"r"` rejimlərinin fərqi nədir? Hansı faylı silir?
2. `f.write("a")` və `f.write("b")` yazsaq fayl necə görünür?
3. `.read()` ilə `.readline()` arasında fərq nədir? `.readline()` fayl bitəndə nə qaytarır?
4. `for setir in f: print(setir)` nə üçün hər sətirdən sonra boş sətir çap edir? Necə düzəltmək olar?
5. `with open(...) as f:` blokundan çıxandan sonra `f.closed` nə verir?
6. `open("yoxdur.txt")` və `open("yoxdur_qovluq/a.txt", "w")` hansı xətanı verir?
7. `json.dump()` ilə `json.dumps()` arasında fərq nədir? `json.loads()` nə qəbul edir?
8. `json.dumps({"seher": "Bakı"})` nə qaytarır? Hərfləri saxlamaq üçün nə yazmaq lazımdır?
9. `json.dumps({1: "a"})` nə verir? Tuple və `None` JSON-da necə yazılır?
10. `csv.reader` ilə `csv.DictReader` arasında fərq nədir? Oxunan `"85"` hansı tipdədir?
11. CSV faylı niyə `newline=""` ilə açılır?
12. `Path("data/todo.json")` üçün `.name`, `.stem`, `.suffix` və `.parent` nədir?
13. `try: ... except FileNotFoundError: ...` hansı hallarda `except` blokuna keçir?
14. Boş (`0` baytlıq) `.json` faylını `json.load()` ilə oxusaq nə baş verir?

**Cavablar:**

1. `"r"` oxuyur, `"w"` yazır və köhnə məzmunu **silir**, `"a"` sona əlavə edir. Silən `"w"`-dir.
2. `ab`, hamısı bir sətirdə, çünki `.write()` yeni sətir əlavə etmir.
3. `.read()` bütün məzmunu, `.readline()` yalnız növbəti sətri qaytarır. Fayl bitəndə boş string (`''`) qaytarır.
4. Hər sətrin sonunda `\n` var və `print` də öz `\n`-ini əlavə edir. Həll: `print(setir.strip())`.
5. `True`, fayl avtomatik bağlanıb.
6. Hər ikisi `FileNotFoundError` (birincisi fayl yoxdur, ikincisi qovluq yoxdur).
7. `dump` fayla yazır, `dumps` string qaytarır. `loads` JSON string-i qəbul edib Python obyekti qaytarır.
8. `'{"seher": "Bak\u0131"}'`. Hərfləri saxlamaq üçün `ensure_ascii=False` yazılır.
9. `'{"1": "a"}'` (açar string olur). Tuple `[...]` (array) olur, `None` isə `null`.
10. `reader` hər sətri list, `DictReader` başlığı açar götürüb dictionary qaytarır. `"85"` string-dir, `int()` lazımdır.
11. Windows-da sətirlər arasında artıq boş sətirlərin yaranmaması üçün.
12. `todo.json`, `todo`, `.json`, `data`.
13. `try` blokunda `FileNotFoundError` yarananda (məsələn, fayl və ya qovluq yoxdur).
14. `json.JSONDecodeError`, çünki boş fayl etibarlı JSON deyil.

---

İstəsəniz bu dərs üçün tapşırıqlar (normal və hard) və quiz CSV faylı da hazırlaya bilərəm.

**Qeyd 1:** `try/except` mövzu siyahınızda ayrıca yoxdur, amma `FileNotFoundError`-u idarə etmək üçün onu 7-ci bölmədə qısa şəkildə izah etdim. Artıq keçmisinizsə, həmin hissəni qısalda bilərsiniz.

**Qeyd 2:** materialdakı kodların əksəriyyətini (yazma/oxuma, `pathlib`, `json`, `csv` nümunələri və xəta mesajları) işə salıb yoxladım və nəticələr burada yazılanlarla üst-üstə düşür. Mini layihənin skeleti isə yalnız şablondur, həll yazılmayıb. İstəsəniz müəllim üçün tam həll variantını da hazırlayaram.

**Qeyd 3:** "Mövzular" linkləri başlıqların mətninə bağlıdır. Başlığın adını dəyişsəniz, uyğun linki də dəyişin. Əvvəlki dərslərdəki kimi, ilk olaraq bir faylda linkləri yoxlayın.
