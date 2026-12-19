
# Tapşırıqlar - Built-in funksiyalar, comprehension və lambda, map, filter

> ### [MATERIAL](./readme.md)

#### Tapşırıqlar

1. `adlar = ["Elnur", "Aysel", "Vüqar", "Nigar", "Tural"]` və `ballar = [85, 42, 90, 55, 38]` verilib.

   * dövr ilə hər tələbənin adını və balını göstərin
   * bal 50 və yuxarıdırsa `keçdi`, əks halda `kəsildi` yazın
2. `ballar = [85, 42, 90, 55, 38]` verilib.

   * dövr ilə balların cəmini hesablayın
   * orta balı tapın və `round()` ilə 1 onluq rəqəmə qədər göstərin
3. `sozler = ["alma", "armud", "gilas", "nar", "heyva", "ər"]` verilib.

   * dövr ilə uzunluğu 4-dən böyük olan sözləri yeni list-ə yığın
   * yeni list-i göstərin
4. Aşağıdakı list verilib.

   ```py
   telebeler = [
       {"ad": "Elnur", "bal": 85},
       {"ad": "Aysel", "bal": 42},
       {"ad": "Vüqar", "bal": 90},
       {"ad": "Nigar", "bal": 55},
       {"ad": "Tural", "bal": 38},
   ]
   ```

   * dövr ilə balı 50 və yuxarı olan tələbələrin adlarını list-ə yığın
   * ən sonda neçə tələbənin keçdiyini göstərin
5. `ballar = [85, 42, 90, 95, 38]` verilib.

   * dövr ilə hər bala 10 əlavə edib yeni list yaradın
   * əgər nəticə 100-dən çox olarsa, həmin bal 100 olsun
6. `adlar = ["Elnur", "Aysel", "Vüqar", "Nigar"]` verilib.

   * dövr ilə hər adı və həmin adın hərf sayını saxlayan dict yaradın
   * dict-i göstərin
7. `adlar = ["Elnur", "Aysel", "Vüqar"]` və `ballar = [85, 42, 90]` verilib.

   * `zip()` ilə hər tələbəni `Elnur - 85` formatında göstərin
   * `zip()` və `dict()` ilə `adlar` və `ballar`-dan dict yaradın
8. `ballar = [85, 42, 90, 55, 38]` verilib.

   * `all()` ilə hamının keçib-keçmədiyini yoxlayın
   * `any()` ilə ən azı bir nəfərin 90 və yuxarı bal toplayıb-toplamadığını yoxlayın
   * nəticələri göstərin
9. `ballar = [85, 42, 90, 55, 38]` və `sozler = ["alma", "armud", "gilas", "nar", "heyva"]` verilib.

   * `sorted()` ilə balları böyükdən kiçiyə sıralayın
   * sözləri uzunluğuna görə sıralayın
   * ilkin list-lərin dəyişmədiyini göstərin
10. Tapşırıq 4-dəki `telebeler` list-indən istifadə edin.

    * `lambda` ilə tələbələri bala görə böyükdən kiçiyə sıralayın
    * ən yüksək bal toplayan 3 tələbənin adını göstərin
11. `ballar = [85, 42, 90, 55, 38]` verilib.

    * list comprehension ilə 50 və yuxarı olan balları seçin
    * list comprehension ilə hər bala 5 əlavə edib yeni list yaradın
    * hər iki nəticəni göstərin
12. Tapşırıq 4-dəki `telebeler` list-indən istifadə edin və `seherler = ["Bakı", "Gəncə", "Bakı", "Şəki", "Gəncə"]` verilib.

    * dict comprehension ilə `{ad: bal}` formatında dict yaradın
    * set comprehension ilə unikal şəhərləri tapın
13. İki ədədin hasilini qaytaran `lambda` yazın.

    * həmin `lambda` ilə `6` və `7` ədədlərinin hasilini göstərin
    * `ededler = [3, 8, 1, 6]` verilib. `map()` və `lambda` ilə hər ədədin kvadratını tapın və göstərin
14. `ballar_str = ["85", "42", "90", "55", "38"]` verilib.

    * `map()` və `int` ilə bu balları ədədə çevirin
    * `filter()` və `lambda` ilə 50 və yuxarı olanları seçin
    * `map()` və `lambda` ilə seçilən hər bala 5 əlavə edin
    * nəticəni göstərin
15. `ballar = [85, 42, 90, 55, 38, 77]` verilib. 60-dan böyük balların hər birinə 10 əlavə edib yeni list yaradın.

    * bunu 3 üsulla edin: normal dövr, list comprehension, `filter()` + `map()` + `lambda`
    * hər üç nəticəni göstərin
    * hansı üsulun daha oxunaqlı olduğunu kommentdə yazın
