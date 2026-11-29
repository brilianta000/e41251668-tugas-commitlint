# Commitlint dan Husky

## Instalasi

```bash
npm install
```

## Pengujian

Commit salah harus ditolak:

```bash
echo test > test.txt
git add test.txt
git commit -m "update file"
```

Commit yang sesuai Conventional Commits harus diterima:

```bash
git commit -m "feat(test): add test file for commitlint validation"
```
