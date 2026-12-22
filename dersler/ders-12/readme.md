# Material - Modullar, venv, pip və standart kitabxana

> ### [TAPŞIRIQLAR ➔](./tapsiriqlar.md)

## Mövzular

* [1. Modul və import](#1-modul-və-import)
* [2. Paket strukturu və import növləri](#2-paket-strukturu-və-import-növləri)
* [3. Virtual environment: venv](#3-virtual-environment-venv)
* [4. pip və requirements.txt](#4-pip-və-requirementstxt)
* [5. Standart kitabxana turu](#5-standart-kitabxana-turu)
* [Ümumi](#ümumi)

## 1. Modul və import

**Modul** sadəcə `.py` faylıdır. Kodu bir faylda saxlamaq əvəzinə, hissələrə bölüb lazım olan yerdə **import** edirik.

Python-un özü ilə gələn hazır modullar var, məsələn `math`:

```python
import math

print(math.sqrt(16))    # 4.0
print(math.pi)          # 3.141592653589793
```

### import-un üç yazılışı

```python
# 1) bütün modulu gətirmək: istifadə edəndə modul adı yazılır
import math
print(math.sqrt(25))

# 2) yalnız lazım olanı gətirmək: modul adı yazılmır
from math import sqrt, pi
print(sqrt(25))

# 3) ad dəyişmək (alias)
import math as m
print(m.sqrt(25))
```

> qeyd: `from math import *` yazmayın. Hansı adların gəldiyi bilinmir və öz adlarınızla qarışa bilər.

### öz modulunu yaratmaq

Eyni qovluqda iki fayl yaradaq. Birinci fayl `hesab.py`:

```python
# hesab.py
def orta(ballar):
    return round(sum(ballar) / len(ballar), 1)


def kecenler(ballar):
    return [bal for bal in ballar if bal >= 50]
```

İkinci fayl `main.py` bu modulu istifadə edir:

```python
# main.py
import hesab

ballar = [85, 42, 90]
print(hesab.orta(ballar))        # 72.3
print(hesab.kecenler(ballar))    # [85, 90]
```

Və ya yalnız lazım olan funksiyanı götürmək:

```python
from hesab import orta

print(orta([85, 42, 90]))    # 72.3
```

> qeyd: Modul **bir dəfə** yüklənir. Eyni modulu ikinci dəfə `import` etsəniz, Python onu yenidən oxumur, yaddaşdakı hazırını verir.

> **Diqqət:** Faylınıza standart modulla eyni ad verməyin (`random.py`, `math.py`, `datetime.py`). Python sizin faylı hazır modulun yerinə götürə bilər və qəribə xətalar çıxar.

### modul introspection

Modul haqqında məlumatı koddan öyrənmək olar:

```python
import hesab

print(hesab.__name__)    # hesab
print(hesab.__doc__)     # Bal hesablama modulu.
print(hesab.__file__)    # faylın tam yolu, məsələn C:\proyekt\hesab.py
print(dir(hesab))        # modulun içindəki bütün adlar
```

| Ad           | Nə verir?                                         |
| :----------- | :------------------------------------------------- |
| `__name__` | modulun adı (birbaşa işləyəndə `__main__`) |
| `__file__` | modul faylının yolu                              |
| `__doc__`  | modulun əvvəlindəki izah mətni (docstring)     |
| `dir(m)`   | modulun içindəki adların siyahısı             |

> qeyd: `math` kimi bəzi daxili modulların `__file__` dəyəri olmaya bilər, çünki onlar `.py` faylı deyil.

## 2. Paket strukturu və import növləri

**Paket** içində bir neçə modul olan qovluqdur. Layihə böyüyəndə faylları qovluqlara bölürük:

```text
magaza/
├── main.py
└── hesabat/
    ├── __init__.py
    ├── bal.py
    └── format.py
```

### `__init__.py`

`__init__.py` qovluğun **paket** olduğunu bildirir. Boş ola bilər. İçinə kod yazsaq, paketi import edəndə o işləyir:

```python
# hesabat/__init__.py
from .bal import orta
```

Bu sayədə istifadə qısalır:

```python
from hesabat import orta           # __init__.py sayəsində
from hesabat.bal import orta       # birbaşa moduldan
```

### absolute və relative import

Paketin **içindəki** modullar bir-birini iki cür import edə bilər:

```python
# hesabat/bal.py
from .format import yuvarla                # relative: "mənim qovluğumdan"
from hesabat.format import yuvarla         # absolute: "layihənin kökündən"
```

```python
# hesabat/format.py
def yuvarla(x):
    return round(x, 1)
```

```python
# hesabat/bal.py
from .format import yuvarla


def orta(ballar):
    return yuvarla(sum(ballar) / len(ballar))
```

```python
# main.py
from hesabat import orta

print(orta([85, 42, 90]))    # 72.3
```

| Növ     | Yazılış                       | Mənası                       |
| :------- | :------------------------------- | :----------------------------- |
| absolute | `from hesabat.format import x` | layihənin kökündən tam yol |
| relative | `from .format import x`        | `.` eyni qovluq              |
| relative | `from ..umumi import x`        | `..` bir qovluq yuxarı      |

> **Qeyd:** relative import olan faylı birbaşa işlətmək olmaz:

```text
python hesabat/bal.py
ImportError: attempted relative import with no known parent package
```

## 3. Virtual environment: venv

### problem

Kompüterdə bir neçə layihəniz var:

* layihə A `requests` kitabxanasının köhnə versiyasını istəyir
* layihə B isə yenisini

**Virtual environment** layihənin öz kiçik Python mühitidir. Quraşdırdığınız kitabxanalar yalnız həmin layihə üçündür.

**Yaratmaq** (layihə qovluğunun içində):

```bash
python -m venv venv
```

Bu, `venv` adlı qovluq yaradırver (adı istənilən ola bilər).

**Aktiv etmək:**

```bash
# Windows (cmd)
venv\Scripts\activate

# Windows (PowerShell)
venv\Scripts\Activate.ps1

# macOS / Linux
source venv/bin/activate
```

Aktiv olanda terminalın əvvəlində `(venv)` yazısı çıxır:

```text
(venv) C:\magaza>
```

**Yoxlamaq:** hansı Python işləyir?

```bash
# Windows
where python

# macOS / Linux
which python
```

Yol layihənizin `venv` qovluğunun içini göstərməlidir.

**Söndürmək:**

```bash
deactivate
```

### vacib qaydalar

* hər layihə üçün **ayrıca** `venv` yaradın
* `venv` qovluğunu **Git-ə əlavə etməyin**, onu başqa yerə köçürməyin. Lazım olsa silib yenidən yaradın
* `.gitignore` faylına yazın:

```text
venv/
__pycache__/
```

> qeyd: PowerShell-də `Activate.ps1` işləməsə, icazə siyasəti bloklayır. Əvəzinə `cmd` istifadə edin və ya IDE-nin terminalından işlədin.

## 4. pip və requirements.txt

**pip** Python kitabxanalarını quraşdıran alətdir. Kitabxanalar [PyPI](https://pypi.org) saytında saxlanılır.

### əsas əmrlər

`venv` **aktiv olanda** yazın:

```bash
pip install requests            # quraşdırmaq
pip install requests==2.31.0    # konkret versiya
pip list                        # quraşdırılanların siyahısı
pip show requests               # kitabxana haqqında məlumat
pip uninstall requests          # silmək
```

### nümunə: requests

`requests` internetdən məlumat götürmək üçün ən çox istifadə olunan kitabxanadır:

```python
import requests

cavab = requests.get("https://jsonplaceholder.typicode.com/todos/1")

print(cavab.status_code)    # 200
print(cavab.json())
# {'userId': 1, 'id': 1, 'title': 'delectus aut autem', 'completed': False}
```

Kitabxana quraşdırılmayıbsa:

```text
ModuleNotFoundError: No module named 'requests'
```

> qeyd: Bu xətanı alanda ilk yoxlayın: `venv` aktivdir? `pip install` həmin `venv`-də edilib?

### requirements.txt

Layihənin hansı kitabxanalara ehtiyacı olduğunu **fayla yazırıq** ki, başqası (və ya gələcəkdə siz) eyni mühiti qura bilsin.

**Yaratmaq:**

```bash
pip freeze > requirements.txt
```

Fayl belə görünür (versiyalar fərqli ola bilər):

```text
certifi==2024.8.30
charset-normalizer==3.3.2
idna==3.8
requests==2.32.3
urllib3==2.2.2
```

`requests`-dən başqa olanlar onun ehtiyac duyduğu kitabxanalardır, `pip` özü quraşdırıb.

**Başqa kompüterdə qurmaq:**

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

### yeni layihənin ardıcıllığı

1. layihə qovluğu yaradırıq
2. `python -m venv venv`
3. `venv`-i aktiv edirik
4. `pip install ...` ilə lazım olanları quraşdırırıq
5. `pip freeze > requirements.txt`
6. `.gitignore`-a `venv/` yazırıq

## 5. Standart kitabxana

quraşdırmadan istifadə edə biləcəyiniz çoxlu hazır modul var. Bunlar `pip install` tələb etmir.

### `math`: riyaziyyat

```python
import math

print(math.sqrt(16))    # 4.0   (kvadrat kök)
print(math.ceil(4.2))   # 5     (yuxarı yuvarlaqlaşdır)
print(math.floor(4.8))  # 4     (aşağı yuvarlaqlaşdır)
print(math.pi)          # 3.141592653589793
```

### `random`: təsadüfi

```python
import random

print(random.randint(1, 6))                       # 1-dən 6-ya qədər təsadüfi ədəd
print(random.choice(["alma", "armud", "gilas"]))  # listdən təsadüfi biri

adlar = ["Elnur", "Aysel", "Vüqar", "Nigar"]
random.shuffle(adlar)                             # listi qarışdırır (yerindəcə)
print(adlar)

print(random.sample(adlar, 2))                    # təkrarsız 2 təsadüfi element
```

Nəticə hər dəfə dəyişir. **Eyni nəticə** lazımdırsa (test üçün) `seed` veririk:

```python
random.seed(1)
print(random.randint(1, 6), random.choice(["alma", "armud", "gilas"]))
# hər işlədəndə eyni: 2 gilas
```

### `datetime`: tarix və vaxt

```python
from datetime import datetime, date, timedelta

indi = datetime(2026, 12, 21, 20, 9)
print(indi)                                  # 2026-12-21 20:09:00
print(indi.strftime("%d.%m.%Y %H:%M"))       # 21.12.2026 20:09

print(indi + timedelta(days=10))             # 2026-12-31 20:09:00
print(date(2026, 12, 31) - date(2026, 12, 21))    # 10 days, 0:00:00

print(datetime.fromisoformat("2026-12-21T20:09:00"))    # mətndən tarix
```

Cari vaxt üçün `datetime.now()` və `date.today()` istifadə olunur.

| Kod    | Mənası       |
| :----- | :------------- |
| `%d` | gün           |
| `%m` | ay             |
| `%Y` | il (4 rəqəm) |
| `%H` | saat           |
| `%M` | dəqiqə       |
| `%S` | saniyə        |

#### timestamp

**Timestamp** 1970-ci il yanvarın 1-i 00:00 (UTC) anından keçən **saniyələrin sayıdır**. Verilənlər bazasında və API-lərdə vaxt çox vaxt belə saxlanılır.

```python
from datetime import datetime, timezone

print(datetime.fromtimestamp(0, tz=timezone.utc))
# 1970-01-01 00:00:00+00:00

vaxt = datetime(2026, 12, 21, 16, 9, tzinfo=timezone.utc)
print(vaxt.timestamp())    # 1797869340.0
```

| Modul        | Nə üçün?           | Nümunə             |
| :----------- | :--------------------- | :------------------- |
| `math`     | riyaziyyat             | `math.sqrt(16)`    |
| `random`   | təsadüfi seçim      | `random.choice(a)` |
| `datetime` | tarix, vaxt, timestamp | `datetime.now()`   |

> qeyd: Standart kitabxanada daha çox modul var (`os`, `json`, `pathlib`, `csv` və s.)

## Ümumi

* **Modul** `.py` faylıdır. `import modul`, `from modul import ad`, `import modul as ad`. Standart modulla eyni adlı fayl yaratmayın.
* Modul haqqında məlumat üçün `__name__`, `__file__`, `__doc__`, `dir()` var.
* **Paket** `__init__.py` olan qovluqdur. **Absolute** import (`from hesabat.bal import x`) kökdən, **relative** import (`from .bal import x`) paketin daxilindən yazılır.
* **`venv`** hər layihəyə ayrıca mühit verir: `python -m venv venv`, aktiv et, işini gör, `deactivate`. Git-ə əlavə etməyin.
* **`pip install`** kitabxana quraşdırır, **`pip freeze > requirements.txt`** siyahı yazır, **`pip install -r requirements.txt`** hamısını quraşdırır.
* **Standart kitabxana:** `math` (riyaziyyat), `random` (təsadüfi), `datetime` (tarix, timestamp,)
