## Bandit Level 4

## Tujuan

Mencari password yang bukan merupakan simbol acak di dalam direktori `inhere`.

## Langkah

1. Masuk ke dalam direktori `inhere`.

```bash
cd inhere
```

2. Cek apa saja file yang ada.

```bash
ls
```

3. Cek semua jenis file.

```bash
file ./*
```

4. Membaca isi file yang berjenis ASCII text.

```bash
cat ./<nama-file-ascii>
```

5. Password ditemukan.

```text
<password>
```

## Yang kupelajari

1. Menggunakan simbol `*` untuk memproses semua file sekaligus.
2. Menggunakan command `file` untuk mengetahui jenis file sebelum membacanya.
