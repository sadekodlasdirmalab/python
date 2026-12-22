# Tapşırıqlar - Modullar, venv, pip və standart kitabxana

> ### [MATERIAL](./readme.md)

#### Tapşırıqlar

1. `math` modulunu `import` edin.

   * `144` ədədinin kvadrat kökünü göstərin
   * `7.1` ədədini floor, `7.9` ədədini aşağı yuvarlaqlaşdırıb nəticələri göstərin
   * `pi` dəyərini göstərin
   * math modulunu `from math import pi, sqrt, floor, ceil` istifadə edərək yazın
2. `hesabla.py` adlı modul yaradın.

   * içində `kvadrat(x)` və `cemle(a, b)` funksiyaları olsun
   * `main.py` faylında `import hesab` yazıb hər iki funksiyanı çağırın və nəticələri göstərin
3. `random` modulu ilə random rəqəm yaradın
4. Yeni virtual environment qurun.

   * `python -m venv venv`
   * `venv`-i aktiv edin
   * `venv`-i aktiv edib `requests` kitabxanasını quraşdırın.
5. `requests` ilə aşağıdakı linkdən kod çəkin (nümunə materialda var).

   * `https://jsonplaceholder.typicode.com/todos/1` ünvanına sorğu göndərin
   * cavabdakı `title` dəyərini göstərin
   * `venv` aktiv olmayanda eyni kodu işlədin və xətanı kommentdə yazın
6. `pip freeze > requirements.txt` ilə fayl yaradın.

   * Faylın içinə baxın (yüklənmiş modullar adları versiyaları ilə verilib)
   * `pip list` ilə modullar baxın
7. `datetime` modulundan istifadə edin.

   * bu günün tarixini `gün.ay.il` formatında göstərin
   * bu gündən 30 gün sonranın tarixini göstərin
   * bu gündən yeni ilə (`2027-01-01`) neçə gün qaldığını hesablayıb göstərin
   * `datetime(2026, 12, 21, 16, 9, tzinfo=timezone.utc)` vaxtının timestamp dəyərini göstərin
   * timestamp-i yenidən tarixə çevirib göstərin
