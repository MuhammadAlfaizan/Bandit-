## Bandit Level 5

## Tujuan

Mencari kata sandi di dalam file yang memiliki ukuran 1033 byte dan non-executable, berada di direktori `inhere`.

## Langkah

1. Masuk ke direktori `inhere`.

```bash
cd inhere
```

2. Periksa isi direktori di dalam `inhere`.

```bash
find .
```

3. Cari file dengan ciri-ciri ukuran 1033 byte dan non-executable.

```bash
find . -type f -size 1033c ! -executable
```

4. Baca isi file yang ditemukan.

```bash
cat ./<path-file-yang-ditemukan>
```

5. Password ditemukan.

```text
<password>
```

## Yang kupelajari

1. Cara mencari file di dalam direktori dengan menggunakan ukuran dan status non-executable.
