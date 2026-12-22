# antitextai: Wiki Skill

Dokumentasi skill `antitextai`: apa yang dilakukannya, cara pakai semua command, aturan yang dijalankan, dan cara memasangnya ke agent.

Sumber utama: [github.com/satriazoid/antitextai](https://github.com/satriazoid/antitextai) (`SKILL.md`, `README.md`, `docs/agent-integration.md`, `docs/architecture.md`).

## Apa itu antitextai

Tool Python (stdlib saja, tanpa dependensi, tanpa network) untuk membuang jejak khas keluaran LLM dari teks, Markdown, dan source code:

- Unicode tak terlihat: zero-width space/joiner, word joiner, BOM di byte 0, soft hyphen, bidi marks, tag characters.
- Kutip keriting, prime, ellipsis `...`, tanda kali/minus, NBSP, spasi Unicode lain.
- Pemisah banner (`# ========`), penanda akhir blok (`# end of loop`), komentar narasi dan langkah.
- Pembuka percakapan (`Certainly!`, `In today's market,`), penutup (`Hope this helps!`), meta sebelum kode.
- Indentasi NBSP, bullet U+2022 di awal baris, variation selector yang menempel di ASCII.

Prinsip: deterministik sebisa mungkin, jujur saat tidak bisa. Yang butuh penilaian manusia dilaporkan, bukan ditulis ulang.

## Instalasi

Opsi 1: pipx (command global `antitextai`):

```bash
pipx install "git+https://github.com/satriazoid/antitextai"
```

Opsi 2: clone repo, langsung jalan tanpa install:

```bash
git clone https://github.com/satriazoid/antitextai.git
cd antitextai
python -m antitextai scan .
```

Butuh Python 3.9+. Lisensi MIT.

## Pemasangan ke agent

Skill mengikuti standar Agent Skills. Salin `SKILL.md` ke folder skill tool Anda:

```bash
bash scripts/install.sh --target all      # semua tool
pwsh scripts/install.ps1 -Target all      # Windows
mkdir -p ~/.claude/skills/antitextai && cp SKILL.md ~/.claude/skills/antitextai/   # manual, Claude Code
```

| Tool | Path proyek | Path global |
| --- | --- | --- |
| Claude Code | `.claude/skills/antitextai/SKILL.md` | `~/.claude/skills/antitextai/SKILL.md` |
| opencode | `.opencode/skills/antitextai/SKILL.md` | `~/.config/opencode/skills/antitextai/SKILL.md` |
| Konvensi `.agents` | `.agents/skills/antitextai/SKILL.md` | `~/.agents/skills/antitextai/SKILL.md` |
| Hermes | `./skills/antitextai/SKILL.md` | `~/.hermes/skills/antitextai/SKILL.md` |
| omp | `.omp/skills/antitextai/SKILL.md` | direktori config omp |
| Qwen Code | `.qwen/skills/antitextai/SKILL.md` | `~/.qwen/skills/antitextai/SKILL.md` |
| Crush | `.crush/skills/antitextai/SKILL.md` | `~/.config/crush/skills/antitextai/SKILL.md` |
| Kilo Code | `.kilo/skills/antitextai/SKILL.md` | `~/.kilo/skills/antitextai/SKILL.md` |

Di Claude Code, skill otomatis jadi slash command `/antitextai`. Agent lain membaca `SKILL.md` lalu menjalankan CLI.

Tool yang membaca file instruksi (bukan skill): Cursor, Copilot, Codex CLI, Windsurf, Cline, Aider, Gemini CLI, Roo Code, goose, Warp. File siap pakai ada di `integrations/` repo.

### Empat fakta yang wajib diketahui agent

1. Jalankan CLI, jangan edit tangan. `clean --write` menerapkan aturan deterministik; `verify --strict` membuktikannya.
2. Em dash (U+2014) dan en dash (U+2013) tidak pernah diganti otomatis. Agent melaporkan, memutuskan per kasus, lalu `verify --allow-dashes` setelah review.
3. Keamanan kode dulu. String literal dan fixture seperti `x = "# end of loop"` atau `url = 'http://x--y/z'` tidak disentuh.
4. Buktikan, jangan klaim. `verify --strict` exit 1 selama masih ada residual.

## Cara pakai semua command

Setiap command menerima file atau direktori; `.` berarti root proyek.

| Command | Fungsi | Bentuk agent | Bentuk CLI |
| --- | --- | --- | --- |
| `scan` | Inventaris jejak per file, tidak mengubah apa pun. `--strict` exit 1 jika ada temuan. | `/antitextai scan .` | `antitextai scan . --strict` |
| `clean` | Jalankan aturan deterministik, cetak hasil; `--write` menulis ulang file; `clean -` baca stdin. | `/antitextai clean --write docs/` | `antitextai clean -` |
| `verify` | Buktikan file bersih dengan assertion milik cleaner. `--strict`, `--allow-dashes`, `--show-clean`. | `/antitextai verify docs/ --strict` | `antitextai verify docs/ --allow-dashes` |
| `scan-fonts` | Tandai `font-family` non-standar di CSS/HTML. Hanya Roboto, Open Sans, Montserrat, Lato, Poppins yang lolos. | `/antitextai scan-fonts src --strict` | `antitextai scan-fonts . --json` |
| `scan-styles` | Laporan jejak prosa: hedging, filler opener, transisi, sign-off AI, bold-keyword list, emoji heading, filler section. Report-only. | `/antitextai scan-styles docs --strict` | `antitextai scan-styles docs` |
| `scan-comments` | Laporan rasio komentar/kode, blok komentar panjang, dinding komentar, docstring spam. | `/antitextai scan-comments src --strict` | `antitextai scan-comments src` |
| `clean-comments` | Hapus blok komentar >= `--min-block` baris (default 4). Lisensi, direktif tool, TODO/FIXME, docstring dipertahankan. | `/antitextai clean-comments src --write` | `antitextai clean-comments src --min-block 6 --write` |
| `scan-word` | Ekstrak teks `.docx` dan laporkan jejak yang sama. Report-only. | `/antitextai scan-word report.docx --strict` | `antitextai scan-word .` |

### Flag global

- `--json`: output machine-readable.
- `--ext .EXT`: batasi ekstensi (boleh diulang).
- `--exclude GLOB`: kecualikan pola file (boleh diulang).
- `--exclude-dir NAME`: kecualikan nama direktori (boleh diulang).
- `--version`: cetak versi.

Flag per command:

- `scan`, `scan-fonts`, `scan-styles`, `scan-comments`, `scan-word`: `--strict` (exit 1 jika ada temuan).
- `clean`: `--write` (tulis ulang di tempat), `--no-bom` (jangan hapus U+FEFF di awal), `--quiet`.
- `verify`: `--strict`, `--allow-dashes`, `--show-clean`.
- `clean-comments`: `--write`, `--min-block N` (default 4), `--quiet`.

### Exit code

| Code | Arti |
| --- | --- |
| `0` | Sukses, tidak ada temuan atau residual. |
| `1` | Ada temuan atau residual. |
| `2` | Kesalahan pemakaian. |

## Library Python

```python
from antitextai import clean, assert_no_artifacts, scan_text

cleaned = clean(open("draft.md", encoding="utf-8").read())
assert_no_artifacts(cleaned)   # raise jika masih ada residual
report = scan_text(cleaned)    # karakter + aturan + hitungan
```

`verify` mengimpor `cleaner.assert_no_artifacts`, jadi verifier dan cleaner tidak bisa berbeda soal arti "bersih".

## Pipeline `clean()`: 8 pass berurutan

1. BOM handling: `U+FEFF` di byte 0 dihapus default; dengan `strip_bom=False` dilepas dulu, dipasang lagi di akhir.
2. Line ending: CRLF/LF dicatat dan dipulihkan.
3. Frontmatter split: blok YAML `---` dipotong sebelum aturan baris apa pun, tetap identik byte demi byte.
4. Character passes: karakter tak terlihat, variation selector, bullet awal baris, NBSP, pemisah baris, translasi smart; underline setext di-mask.
5. Frames to fixpoint: interjeksi, adverbial opener, complementizer, gestur tengah paragraf; tiap rule memakan kata berikutnya dan menghuruf-besarkan ulang.
6. Whole-line deletions: baris fluff, sign-off, meta sebelum kode, penanda akhir, narasi, komentar langkah, separator.
7. Whitespace: spasi ekor dipangkas, 3+ newline diringkas jadi satu baris kosong.
8. Restore: underline setext, line ending asli, BOM yang disimpan.

Sifat: idempoten, `clean(clean(x)) == clean(x)`.

## Yang sengaja tidak disentuh

- Em dash (U+2014) dan en dash (U+2013): `2019-2021`, `Jean-Luc`, `word-word` butuh jawaban berbeda. `verify` menandai; `--allow-dashes` membisukan setelah review.
- String literal dan fixture: `x = "# end of loop"`, `url = 'http://x--y/z'` aman karena prefix komentar hanya dihitung di awal baris atau setelah spasi.
- Docstring kontrak: helper internal sepele bisa jadi kandidat; docstring dengan unit, rentang, raises, atau API publik tetap.
- WHAT-comment dan penamaan identifier: butuh bacaan manusia.
- Karakter `keep`: Latin beraksen, Yunani, CJK, simbol matematika.

## Pre-commit hook

```yaml
repos:
  - repo: https://github.com/satriazoid/antitextai
    rev: main
    hooks:
      - id: antitextai
      - id: antitextai-verify
```

## Contoh sebelum/sesudah

Repo punya `examples/demo_before.md` dan `examples/demo_after.md`; tes `tests/test_examples.py` menjaga output tetap byte-exact. Demo live di `index.html` di folder ini memakai port JavaScript dari `clean()`, `scan()`, dan `verify()` dengan hasil yang diverifikasi sama dengan `demo_after.md`.

## Website ini

Folder ini (`Website/Antitextai`) adalah situs statis vanilla tanpa build dan tanpa dependensi:

- `index.html`: halaman utama (hero, demo live, 8 keluarga jejak, refuses, pipeline, cara pakai 8 command, 4 scanner, CLI & library, agent integration, design decisions, CTA install). Tersedia 3 bahasa: EN / ID / 中文 lewat tombol di header.
- `styles.css`: tema gelap mengikuti referensi reppl.one/designers (token warna, radius 12/20/28, Inter Tight + JetBrains Mono).
- `app.js`: port JavaScript `clean()`, `scan()`, `verify()`, demo live, kamus i18n, simpan bahasa di `localStorage` (`antitextai-lang`).

Buka `index.html` langsung di browser untuk menjalankan demo; tidak butuh server.
