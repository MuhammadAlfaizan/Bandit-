## Bandit Level 19

## Tujuan

Membaca password yang hanya bisa diakses menggunakan setuid.

## Langkah

1. Periksa apakah file setuid-nya ada.

```bash
ls -la
```

2. Tes gunakan file setuid-nya tanpa argumen.

```bash
./bandit20-do
```

3. Baca password `bandit20` menggunakan file setuid tersebut.

```bash
./bandit20-do cat /etc/bandit_pass/bandit20
```

4. Password ditemukan.

```text
<password>
```

## Yang kupelajari

1. Penggunaan setuid untuk menjalankan command sebagai user lain.
