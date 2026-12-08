# senja-runner

Repo **publik**, isinya cuma workflow untuk jalan. Tidak ada crawler, tidak ada `hunt.toml`, tidak ada hasil di sini.

## Kenapa repo ini publik?

Menit GitHub Actions di repo publik itu gratis tanpa batas. Repo private `senja-vault` tidak pernah menjalankan workflow, jadi kuotanya tidak terpakai.

## Cara kerja

1. Pencet **Actions → Hunt → Run workflow** di repo ini (atau `gh workflow run hunt.yml`).
2. Workflow checkout repo private `senja-vault` pakai secret `VAULT_TOKEN` (fine-grained PAT, hanya repo itu saja).
3. Tools + nuclei templates di-cache di repo ini (`actions/cache`), jadi run berikutnya tidak download ulang.
4. Crawler jalan dari `senja-vault`, rate-limit sesuai `hunt.toml`.
5. Hasil di-push balik ke `senja-vault/results/` — **tidak** disimpan di repo publik ini.

## Yang perlu disiapkan sekali saja (oleh pemilik repo)

- Buat fine-grained PAT di GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens:
  - Resource owner: `lonion-1`, Repository access: Only select repositories → `senja-vault`
  - Permissions: Contents → Read and write
  - Expiry: 90 hari (perpanjang bila habis)
- Simpan PAT itu sebagai secret di repo **publik** ini: Settings → Secrets and variables → Actions → New repository secret, nama `VAULT_TOKEN`.
- Jangan pernah echo / commit PAT itu ke mana pun.
