# Tapşırıqlar - Fayllarla işləmək, JSON və CSV

> ### 📖[ MATERIAL](./readme.md)


---

## Mətn faylları

1. `melumat.txt` faylı yaradın və `"w"` rejimi ilə içinə 3 sətir yazın:

   * `Mən Python öyrənirəm`
   * `Fayllarla işləmək maraqlıdır`
   * `Bu üçüncü sətirdir`
   * sonda `.close()` ilə faylı bağlayın
2. `melumat.txt` faylını `"r"` rejimi ilə açın

   * `.read()` ilə bütün məzmunu oxuyub `print` edin.
   * eyni məzmunu `print(repr(metn))` ilə də göstərin və `\n` işarələrini görün
3. `"a"` rejimi ilə `melumat.txt` faylına iki yeni sətir əlavə edin

   * `"w"` ilə  `"a"` fərqini kommentdə yazın
4. `melumat.txt` faylı ilə

   * ilk iki sətrini oxuyun (readline)
   * list kimi alıb for ilə oxuyun (readlines)
   * `.strip()` ilə `\n`-i silin
5. `with` istifadə edin: `seherler = ["Bakı", "Gəncə", "Şəki", "Sumqayıt"]` listini `seherler.txt` faylına hər şəhər ayrı sətirdə olmaqla yazın.
6. `seherler.txt` faylını oxuyub aşağıdakıları göstərin

   * fayldakı sətirlərin sayı
   * ən uzun adlı şəhər
   * `"a"` hərfi ilə başlayan və ya `"a"` hərfi olan şəhərlərin sayı

   > **Kömək:** əvvəlcə  `siyahi = [setir.strip() for setir in f]` ilə list yaradın, sonra `len()`, `max(siyahi)` istifadə edin.
   >
7. istifadəçidən `input()` ilə qeyd alın və `qeydler.txt` faylının **sonuna** əlavə etsin. While loopdan istifadə edin və "bitir" sözü gələndə proqram bitsin

   * proqram `"bitir"` yazılana qədər qeyd almağa davam etsin
   * proqram bitəndə fayldakı bütün qeydləri göstərsin

---

## Binary fayllar

9. Binary rejimlə bunları edin:

   * `data.bin` faylına `"wb"` ilə `"Salam Bakı"` əlavə edin
   * daha sonra `data.bin` faylın oxuyun `open("data.bin", "rb", encoding="utf-8")`
   * Bu dəfə `"Salam Bakı".encode("utf-8")` istifadə edərək yazın və yenidən oxuyun, fərqin kommentdə yazın

   > **Nümunə**
   >
   > ```python
   > with open("data.bin", "wb") as f:
   >     f.write("Salam Bakı".encode("utf-8"))
   > ```
   >

---

## pathlib və os

11. `pathlib` ilə işləyin:

    * `Path("data.txt")` cığırını yaradın
    * `p.suffix` faylın uzantısın göstərin
    * `p.exists()` if ilə faylın varlığın yoxlayın
    * `p.is_file()` faylın fayl yoxsa qovluq olduğuna baxın
12. Olmayan `file.txt` faylını oxumağa çalışın:

    * əvvəlcə xətanı `try / except` olmadan görün
    * sonra `FileNotFoundError`  üçün ayrı `except` blokl yazın
    * eyni işi `Path.exists()` ilə yoxlayın
