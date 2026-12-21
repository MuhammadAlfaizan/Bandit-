## Bandit Level 18

## Tujuan

Membaca password yang berada pada file `readme` di `bandit18`, tapi tidak bisa login.

## Langkah

1. Tes masuk ke `bandit18` menggunakan password yang didapat sebelumnya.

```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220
```

2. Periksa file yang ada pada `bandit18`.

```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220 ls
```

3. Baca isi file `readme`.

```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme
```

4. Password ditemukan.

```text
<password>
```

## Yang kupelajari

1. Membaca dan melihat file walaupun tidak bisa login, dengan menjalankan command langsung lewat SSH.
