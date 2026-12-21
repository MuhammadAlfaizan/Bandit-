## Bandit Level 9

## Tujuan

Mencari password dalam bentuk string yang ditandai tanda `=` di antara simbol dan kata acak.

## Langkah

1. Periksa apakah file yang dimaksud ada.

```bash
ls
```

2. Cari string yang didahului tanda `=` dan hanya muncul sekali.

```bash
strings data.txt | uniq -u | grep "="
```

3. Password ditemukan.

```text
<password>
```

## Yang kupelajari

1. Cara mencari hanya string di dalam file dengan command `strings`.
