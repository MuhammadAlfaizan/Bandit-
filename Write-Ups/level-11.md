## Bandit Level 11

## Tujuan

Membaca password di dalam file yang sudah di-rotasi 13 posisi.

## Langkah

1. Cek file yang dimaksud.

```bash
ls
```

2. Baca file dengan melakukan translate terhadap huruf yang sudah di-rotasi 13 posisi.

```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

3. Password ditemukan.

```text
<password>
```

## Yang kupelajari

1. Melakukan translate terhadap teks dalam file dengan command `tr`.
