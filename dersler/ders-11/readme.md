# Material - built-in funksiyalar, comprehension və lambda, map, filter

> ### [TAPŞIRIQLAR ➔](https://claude.ai/chat/tapsiriqlar.md)

## Mövzular

* [1. Xatırlatma: list və dövr](https://claude.ai/chat/b4d76165-bbe4-4643-9152-e024c7d3e40a#1-xat%C4%B1rlatma-list-v%C9%99-d%C3%B6vr)
* [2. Dövr ilə əl ilə süzmək (filter)](https://claude.ai/chat/b4d76165-bbe4-4643-9152-e024c7d3e40a#2-d%C3%B6vr-il%C9%99-%C9%99l-il%C9%99-s%C3%BCzm%C9%99k-filter)
* [3. Dövr ilə məlumatı dəyişmək](https://claude.ai/chat/b4d76165-bbe4-4643-9152-e024c7d3e40a#3-d%C3%B6vr-il%C9%99-m%C9%99lumat%C4%B1-d%C9%99yi%C5%9Fm%C9%99k)
* [4. Hazır funksiyalar: zip, any, all, round, sorted](https://claude.ai/chat/b4d76165-bbe4-4643-9152-e024c7d3e40a#4-haz%C4%B1r-funksiyalar-zip-any-all-round-sorted)
* [5. Comprehension: qısa yol](https://claude.ai/chat/b4d76165-bbe4-4643-9152-e024c7d3e40a#5-comprehension-q%C4%B1sa-yol)
* [6. lambda, map və filter](https://claude.ai/chat/b4d76165-bbe4-4643-9152-e024c7d3e40a#6-lambda-map-v%C9%99-filter)
* [Ümumi](https://claude.ai/chat/b4d76165-bbe4-4643-9152-e024c7d3e40a#%C3%BCmumi)

## 1. dövrlər

**List** bir neçə dəyəri bir yerdə saxlayır:

```python
adlar = ["Elnur", "Aysel", "Vüqar"]
ballar = [85, 42, 90]

print(adlar[0])        # Elnur
adlar.append("Nigar")  # sona əlavə edir
```

**`for` dövrü** ilə hər elementə bir-bir baxırıq:

```python
for ad in adlar:
    print(ad)
```

```text
Elnur
Aysel
Vüqar
Nigar
```

**Dövr + `if`:** hər elementə baxıb qərar veririk:

```python
for bal in ballar:
    if bal >= 50:
        print(bal, "keçdi")
    else:
        print(bal, "kəsildi")
```

```text
85 keçdi
42 kəsildi
90 keçdi
```

**Cəm hesablamaq** üçün dövr içində dəyişəni artırırıq:

```python
cem = 0
for bal in ballar:
    cem += bal
print(cem)    # 217
```

## 2. Dövr ilə filter

**Filterləmək** bütün elementlərdən yalnız bizə lazım olanları saxlamaq deməkdir

### yalnız uzun sözlər

```python
sozler = ["alma", "armud", "gilas", "nar", "heyva"]

uzunlar = []
for soz in sozler:
    if len(soz) >= 5:
        uzunlar.append(soz)

print(uzunlar)    # ['armud', 'gilas', 'heyva']
```

### yalnız keçən tələbələr

Hər tələbə bir `dict`-dir (ad və bal):

```python
telebeler = [
    {"ad": "Elnur", "bal": 85},
    {"ad": "Aysel", "bal": 42},
    {"ad": "Vüqar", "bal": 90},
    {"ad": "Nigar", "bal": 55},
    {"ad": "Tural", "bal": 38},
]

kecenler = []
for telebe in telebeler:
    if telebe["bal"] >= 50:
        kecenler.append(telebe["ad"])

print(kecenler)    # ['Elnur', 'Vüqar', 'Nigar']
```

Cüt ədədləri seçmək də eyni şablondur:

```python
ededler = [1, 2, 3, 4, 5, 6]

cutler = []
for eded in ededler:
    if eded % 2 == 0:
        cutler.append(eded)

print(cutler)    # [2, 4, 6]
```

## 3. Dövr ilə məlumatı dəyişmək

### hər bala 5 əlavə etmək (yeni list)

```python
ballar = [85, 42, 90, 55, 38]

bonuslu = []
for bal in ballar:
    bonuslu.append(bal + 5)

print(bonuslu)    # [90, 47, 95, 60, 43]
```

Mətni də eyni üsulla dəyişə bilərik:

```python
adlar = ["Elnur", "Aysel", "Vüqar"]

boyuk = []
for ad in adlar:
    boyuk.append(ad.upper())

print(boyuk)    # ['ELNUR', 'AYSEL', 'VÜQAR']
```

### hər söz və hərf sayı

Dict-ə əlavə etmək üçün `dict[açar] = dəyər` yazırıq:

```python
sozler = ["alma", "armud", "gilas", "nar", "heyva"]

uzunluq = {}
for soz in sozler:
    uzunluq[soz] = len(soz)

print(uzunluq)
# {'alma': 4, 'armud': 5, 'gilas': 5, 'nar': 3, 'heyva': 5}
```

## 4. Hazır funksiyalar: zip, any, all, round, sorted

Python-da bəzi tez-tez lazım olan işlər üçün **hazır funksiyalar** var. Bunları dövrlə özümüz də yaza bilərdik, amma hazırı daha qısa və təhlükəsizdir.

### `zip()`: iki listi yan-yana qoşmaq

```python
adlar = ["Elnur", "Aysel", "Vüqar"]
ballar = [85, 42, 90]

for ad, bal in zip(adlar, ballar):
    print(ad, "-", bal)
```

```text
Elnur - 85
Aysel - 42
Vüqar - 90
```

İki listdən **dict** düzəltmək:

```python
print(dict(zip(adlar, ballar)))
# {'Elnur': 85, 'Aysel': 42, 'Vüqar': 90}
```

> qeyd: Listlərin uzunluğu fərqlidirsə, `zip` qısa olana görə dayanır.

### `any()` və `all()`: "biri" və "hamısı"

Bu funksiyalar `True` / `False` dəyərlərindən ibarət listlə işləyir.

* `any(...)`: **ən azı biri** `True`-dursa `True` qaytarır.
* `all(...)`: **hamısı** `True`-dursa `True` qaytarır.

```python
ballar = [85, 42, 90]

neticeler = []
for bal in ballar:
    neticeler.append(bal >= 50)

print(neticeler)          # [True, False, True]
print(all(neticeler))     # False  (hamı keçməyib)
print(any(neticeler))     # True   (ən azı biri keçib)
```

> Boş listdə: `all([])` → `True`, `any([])` → `False`.

### `round()`: yuvarlaqlaşdırmaq

Orta balı hesablayanda çox rəqəmli ədəd çıxır, `round()` onu qısaldır:

```python
orta = sum([85, 42, 90]) / 3
print(orta)               # 72.33333333333333
print(round(orta, 1))     # 72.3   (1 onluq rəqəm)
print(round(orta))        # 72     (tam ədəd)
```

> qeyd: Python `round()` etdikdə yarım qiymətləri **ən yaxın cüt ədədə** yuvarlaqlaşdırır: `round(2.5)` → `2`, `round(3.5)` → `4`.

### `sorted()`: sıralamaq

```python
ballar = [85, 42, 90, 55, 38]

print(sorted(ballar))                  # [38, 42, 55, 85, 90]
print(sorted(ballar, reverse=True))    # [90, 85, 55, 42, 38]
print(ballar)                          # dəyişmir: [85, 42, 90, 55, 38]
```

`sorted()` **yeni list** qaytarır, köhnəsi dəyişmir.

**`key=`:** nəyə görə sıralayaq? Sözləri uzunluğuna görə:

```python
sozler = ["alma", "armud", "gilas", "nar", "heyva"]
print(sorted(sozler, key=len))
# ['nar', 'alma', 'armud', 'gilas', 'heyva']
```

**Tələbələri bala görə sıralamaq:** `key`-ə "bal götür" funksiyasını veririk:

```python
def bala_gore(telebe):
    return telebe["bal"]

reytinq = sorted(telebeler, key=bala_gore, reverse=True)

for telebe in reytinq:
    print(telebe["ad"], telebe["bal"])
```

```text
Vüqar 90
Elnur 85
Nigar 55
Aysel 42
Tural 38
```

### Digər hazır funksiyalar

| Funksiya   | Nə edir?     | Nümunə                       |
| :--------- | :------------ | :----------------------------- |
| `sum(a)` | cəm          | `sum([85, 42, 90])`→`217` |
| `max(a)` | ən böyük   | `max([85, 42, 90])`→`90`  |
| `min(a)` | ən kiçik    | `min([85, 42, 90])`→`42`  |
| `len(a)` | element sayı | `len([85, 42, 90])`→`3`   |

## 5. Comprehension: qısa yol

Bu, bildiyimiz dövrün qısa yazılış formasıdır.

### List comprehension

**Filter:** keçən ballar

```python
ballar = [85, 42, 90, 55, 38]

# Normal dövr
kecenler = []
for bal in ballar:
    if bal >= 50:
        kecenler.append(bal)

# Qısa yol
kecenler = [bal for bal in ballar if bal >= 50]

print(kecenler)    # [85, 90, 55]
```

**Dəyişmək:** hər bala 5 bonus

```python
# Normal dövr
bonuslu = []
for bal in ballar:
    bonuslu.append(bal + 5)

# Qısa yol
bonuslu = [bal + 5 for bal in ballar]

print(bonuslu)    # [90, 47, 95, 60, 43]
```

### Dict comprehension

```python
sozler = ["alma", "armud", "gilas", "nar", "heyva"]

# Normal dövr
uzunluq = {}
for soz in sozler:
    uzunluq[soz] = len(soz)

# Qısa yol
uzunluq = {soz: len(soz) for soz in sozler}

print(uzunluq)    # {'alma': 4, 'armud': 5, 'gilas': 5, 'nar': 3, 'heyva': 5}
```

### Set comprehension

**Set** təkrarları silir. Məsələn, unikal şəhərlər:

```python
seherler = ["Bakı", "Gəncə", "Bakı", "Şəki", "Gəncə"]

unikal = {seher for seher in seherler}
print(unikal)    # {'Bakı', 'Gəncə', 'Şəki'}  (sıra dəyişə bilər)
```


| Növ           | Yazılış              | Nəticə |
| :------------- | :---------------------- | :------- |
| **list** | `[ifadə for x in a]` | list     |
| **dict** | `{k: v for x in a}`   | dict     |
| **set**  | `{ifadə for x in a}` | set      |

### Əsas qayda

> **Əgər bir sətirlik yazılış oxumaq çətindirsə, normal dövr yazın.**

Aşağıdakı kimi bir şey görsəniz, normal dövrə qayıdın:

```python
# ✅ Normal dövr: daha aydın
netice = []
for t in telebeler:
    if t["bal"] >= 50 and len(t["ad"]) > 4:
        netice.append(t["ad"].upper())

# ❌ Oxumaq çətindir
netice = [t["ad"].upper() for t in telebeler if t["bal"] >= 50 and len(t["ad"]) > 4]
```

## 6. lambda, map və filter

### `lambda`: qısa, adsız funksiya

Adi funksiya

```python
def balQaytar(telebe):
    return telebe["bal"]
```

`lambda` eyni işi **bir sətirdə, adsız** görür:

```python
lambda telebe: telebe["bal"]
```

`return` yazılmır, nəticə avtomatik qaytarılır.

Tələbələri bala görə sırala

```python
reytinq = sorted(telebeler, key=lambda telebe: telebe["bal"], reverse=True)
```

Bir neçə sadə nümunə:

```python
print((lambda x: x + 5)(80))           # 85
print((lambda a, b: a + b)(10, 20))    # 30
```

> **Qayda:** lambda yalnız **bir sətirlik, bir dəfəlik** işlər üçündür. Mürəkkəbdirsə və ya təkrar istifadə olunacaqsa, `def` yazın.

### `map()`: hər elementi dəyişmək

`map(funksiya, list)` funksiyanı **hər elementə** tətbiq edir.

```python
ballar = [85, 42, 90, 55, 38]

bonuslu = list(map(lambda bal: bal + 5, ballar))
print(bonuslu)    # [90, 47, 95, 60, 43]
```

Hazır funksiya ilə daha rahatdır:

```python
print(list(map(len, ["alma", "armud", "gilas", "nar", "heyva"])))
# [4, 5, 5, 3, 5]

print(list(map(int, ["85", "42", "90"])))    # [85, 42, 90]
```

### `filter()`: şərtə uyğunları seçmək

`filter(funksiya, list)` funksiya `True` qaytaran elementləri saxlayır. Bölmə 2-dəki "süzmək" naxışıdır.

```python
kecenler = list(filter(lambda bal: bal >= 50, ballar))
print(kecenler)    # [85, 90, 55]
```

> qeyd:  `map()` və `filter()` birbaşa list yox, xüsusi obyekt qaytarır. Nəticəni görmək üçün **`list(...)`** içinə salmaq lazımdır.

### üç yol

**keçən ballara 5 bonus əlavə etmək** 

```python
# 1) Normal dövr: ən aydın
netice = []
for bal in ballar:
    if bal >= 50:
        netice.append(bal + 5)

# 2) Comprehension: qısa və hələ də oxunaqlı
netice = [bal + 5 for bal in ballar if bal >= 50]

# 3) filter + map + lambda: ən çətin oxunan
netice = list(map(lambda bal: bal + 5, filter(lambda bal: bal >= 50, ballar)))

print(netice)    # [90, 95, 60]
```

## Ümumi

* **Dövr + `if` + `append`:** süzmək üçündür (bəzi elementləri seçirik). **Dövr + `append`** isə dəyişmək üçündür (hər elementi dəyişirik). Dict üçün `d[açar] = dəyər` yazılır.
* **`zip(a, b)`** iki listi cütləşdirir, `dict(zip(a, b))` ilə dict düzəldilir.
* **`any()` / `all()`:** "ən azı biri" və "hamısı". Boş listdə `any([])` → `False`, `all([])` → `True`.
* **`round(x, n)`** yuvarlaqlaşdırır (`round(2.5)` → `2`), **`sorted(a, key=..., reverse=...)`** isə yeni sıralı list qaytarır.
* **Comprehension** dövrün qısa yazılışıdır: `[x for x in a if şərt]`, `{k: v for ...}`, `{x for ...}`. Oxumaq çətindirsə,  **normal dövr yazın** .
* **`lambda`** adsız, bir sətirlik funksiyadır. **`map()`** dəyişir, **`filter()`** süzür, hər ikisi üçün `list(...)` lazımdır. Bunlar comprehension-un daha əlverişsiz variantı olduğu üçün sona saxlanılıb.
* **Əsas fikir:** qısa kod yaxşıdır, amma  **oxunaqlı kod daha yaxşıdır** .
