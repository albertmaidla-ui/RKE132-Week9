# RKE132 – 9. nädal: andmete kirjutamine tekstifaili

Selles tunnis loeme andmeid tekstifailist töömällu ja kirjutame need faili tagasi.
Faili avamise režiimid:

| Režiim | Mida teeb |
|:--|:--|
| `"r"` | loeb faili (fail peab olemas olema) |
| `"a"` | lisab sisu faili lõppu |
| `"w"` | tühjendab faili ja kirjutab uue sisu |

## Failid

```text
read_from_file.py   read_from_file(): loeb faili ridade nimekirjaks ja prindib need
add_to_file.py      add_task_to_file(): lisab faili lõppu uue ülesande ("a")
write_to_file.py    use_write_mode(): avab faili režiimis "w", mis teeb faili tühjaks
sort_from_file.py   sort_data_alph(): sorteerib read tähestiku järgi ja kirjutab faili tagasi
task_numbering.py   number_the_tasks(): nummerdab read (1., 2., 3. ...) ja kirjutab faili tagasi
data/todo.txt       ülesannete nimekiri
```

Andmed loetakse enne töötlemist mällu (nimekirja), sest režiim `"w"` tühjendab faili
kohe avamisel. Kui loeksime ja kirjutaksime korraga, kaoks failist sisu.

## Käivitamine

Käivita selles kaustas, näiteks:

```text
python read_from_file.py
python add_to_file.py
python sort_from_file.py
python task_numbering.py
```

`write_to_file.py` teeb faili `data/todo.txt` tühjaks.
