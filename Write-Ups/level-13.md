## Bandit Level 13

## Tujuan

Masuk ke `bandit14` dengan menggunakan private key yang disediakan untuk membaca password di `/etc/bandit_pass/bandit14`.

## Langkah

1. Lihat apa saja yang tersedia.

```bash
ls
```

2. Baca private key dan hint jika diperlukan.

```bash
cat sshkey.private
```

3. Salin isi file private key, lalu keluar dari `bandit13`.

```bash
exit
```

4. Buat file baru bernama `sshkey.private`, lalu paste isi private key di dalamnya.

```bash
touch sshkey.private
```

5. Atur permission private key supaya dapat dipakai untuk login.

```bash
chmod 600 sshkey.private
```

6. Pastikan berada di direktori tempat file tersimpan, lalu login ke `bandit14`.

```bash
ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
```

7. Baca isi file yang terletak di `/etc/bandit_pass/bandit14`.

```bash
cat /etc/bandit_pass/bandit14
```

8. Password ditemukan.

```text
<password>
```

## Yang kupelajari

1. Penggunaan private key untuk login SSH.
2. Pengaturan hak akses file dengan `chmod`.
3. Membuat file dari terminal.
