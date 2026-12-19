## Bandit Level 1

## Tujuan

Mencari password di dalam file yang bernama `-`.

## Langkah

1. Periksa apakah ada file yang bernama `-`.

```bash
ls
```

2. Setelah itu, baca isi file tersebut.

```bash
cat ./-
```

3. Password ditemukan.

```text
<password>
```

## Yang kupelajari

1. Cara membaca file yang namanya menggunakan simbol `-`, yaitu dengan menuliskan path-nya sebagai `./-` supaya tidak dianggap sebagai opsi command.
