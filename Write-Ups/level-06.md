## Bandit Level 6

## Tujuan

Mencari password dalam file yang memiliki properti user `bandit7`, group `bandit6`, dan ukurannya 33 byte.

## Langkah

1. Cari di mana file berada di dalam direktori berdasarkan propertinya.

```bash
find / -type f -user bandit7 -group bandit6 -size 33c
```

2. Tambahkan penanganan pesan error supaya output-nya bersih.

```bash
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

3. Baca isi file yang ditemukan.

```bash
cat <path-file-yang-ditemukan>
```

4. Password ditemukan.

```text
<password>
```

## Yang kupelajari

1. Mencari file yang berada di direktori berdasarkan user dan group.
2. Menangani pesan error dengan `2>/dev/null`.
