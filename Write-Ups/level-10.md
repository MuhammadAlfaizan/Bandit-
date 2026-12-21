## Bandit Level 10

## Tujuan

Mencari password dalam teks yang sudah ter-encode base64.

## Langkah

1. Periksa apakah file yang dimaksud ada.

```bash
ls
```

2. Decode isi file menggunakan base64.

```bash
base64 -d data.txt
```

3. Password ditemukan.

```text
<password>
```

## Yang kupelajari

1. Melakukan decode base64 dengan command `base64 -d`.
