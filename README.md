# Sade Kalsin — Quarterly scaffolding audit

> **Standalone.** Split from the [KutAI](https://github.com/msakirc/kutai) monorepo (`packages/sade_kalsin/`), where it is developed. It does not need the KutAI app; its test suite passes with only its declared dependencies installed.

> Turkish for "let it stay simple".

[English](#english) · [Türkçe](#türkçe)

<a id="english"></a>

## Purpose

Agent frameworks accrete scaffolding that newer models no longer need. Sade Kalsin
makes every layer of KutAI defend its existence once a quarter. It walks each package
under `packages/` and each top-level directory under `src/`, measures it (lines of
code, public symbols, test files, distinct imports, last commit), ranks the layers by
a hot-spot score that favours big, old, untested code, and writes a Markdown report
that asks four blunt questions per layer — starting with "What does this layer do that
bash + Claude can't?".

**It does NOT** change, delete or refactor anything, and it does not answer its own
questions: the report is input for a human (or agent) review. No LLM calls, standard
library only.

## Install

```bash
pip install "sade_kalsin @ git+https://github.com/msakirc/sade-kalsin.git"
```

Requires Python 3.10+. Sibling KutAI packages are installed from their own repositories.

## Quick start

```python
from pathlib import Path

from sade_kalsin import rank_hot_spots, walk_layers

layers = walk_layers(Path("."))           # packages/* and src/* under a repo root
for layer in rank_hot_spots(layers)[:3]:  # hottest first
    print(layer.name, layer.loc, "LOC,", layer.test_count, "tests")
```

## Public API

```powershell
python -m sade_kalsin audit                    # current quarter -> docs/audits/<YYYY-Qn>-bash-audit.md
python -m sade_kalsin audit --quarter 2026-Q4 --layer mr_roboto --root . --out-dir out/
```

```python
from pathlib import Path
from sade_kalsin.audit_report import run_audit, rank_hot_spots
from sade_kalsin.inventory import walk_layers

summary = run_audit(root=Path("."), quarter=None, out_dir=None, layer_filter=None)
# -> {"ok": True, "quarter", "report_path", "layer_count", "total_loc", ...}
hot = rank_hot_spots(walk_layers(Path(".")))   # -> list[LayerReport], hottest first
```

Hot-spot score: `log1p(LOC) × age_factor × 1/(1 + test_count)`, where
`age_factor = 1 + months_since_last_commit / 12`, clamped to 1–4 (2.0 when git history
is unavailable).

## Dependencies

- Standard library only. `git` on `PATH` is optional (last-touched dates).
- Scheduling: a quarterly job (1 Jan / Apr / Jul / Oct, 09:00) in General Beckman's
  scheduled jobs runs Mr. Roboto's `run_bash_audit` mechanical action.

## Tests

```powershell
python -m pytest packages/sade_kalsin/tests
```

## In KutAI

A quarterly General Beckman cron runs it through Mr. Roboto's `run_bash_audit` action and posts the report. Source: [`packages/sade_kalsin/`](https://github.com/msakirc/kutai/tree/main/packages/sade_kalsin) in the [KutAI monorepo](https://github.com/msakirc/kutai), where this package is developed.

## Status and limitations

- Standalone: it does not import the KutAI app, and its tests pass with only its declared dependencies.
- Version 0.1.0, part of a personal research project. Developed and tested on Windows 11 with Python 3.10; other platforms are untested.
- It expects a `packages/*` + `src/*` layout like KutAI's.

## License

[PolyForm Strict License 1.0.0](https://github.com/msakirc/kutai/blob/main/LICENSE). Individuals may use it for personal, noncommercial purposes, and so may charities, schools, public research bodies and government institutions. **Companies need written permission**, and nobody may change or redistribute it. For a license, [contact me on GitHub](https://github.com/msakirc).

---
<a id="türkçe"></a>
## Türkçe

### Amaç

Ajan çerçeveleri, yeni modellerin artık ihtiyaç duymadığı iskele kodu biriktirir. Sade
Kalsin, KutAI'nin her katmanını üç ayda bir varlığını savunmaya zorlar. `packages/`
altındaki her paketi ve `src/` altındaki her üst düzey klasörü gezer, ölçer (kod
satırı, genel sembol, test dosyası, farklı içe aktarım, son commit), katmanları büyük,
eski ve testsiz kodu öne çıkaran bir sıcak nokta puanıyla sıralar ve her katman için
dört sert soru soran bir Markdown raporu yazar — ilki "Bu katman bash + Claude'un
yapamadığı neyi yapıyor?".

Hiçbir şeyi **değiştirmez, silmez ya da yeniden düzenlemez** ve kendi sorularını
yanıtlamaz: rapor bir insan (ya da ajan) incelemesi için girdidir. LLM çağrısı yoktur,
yalnızca standart kütüphane kullanır.

### Kurulum

```bash
pip install "sade_kalsin @ git+https://github.com/msakirc/sade-kalsin.git"
```

Python 3.10+ gerekir. Kardeş KutAI paketleri kendi depolarından kurulur.

### Hızlı başlangıç

```python
from pathlib import Path

from sade_kalsin import rank_hot_spots, walk_layers

layers = walk_layers(Path("."))           # packages/* and src/* under a repo root
for layer in rank_hot_spots(layers)[:3]:  # hottest first
    print(layer.name, layer.loc, "LOC,", layer.test_count, "tests")
```

### Genel API

```powershell
python -m sade_kalsin audit                    # bu çeyrek -> docs/audits/<YYYY-Qn>-bash-audit.md
python -m sade_kalsin audit --quarter 2026-Q4 --layer mr_roboto
```

### Testler

```powershell
python -m pytest packages/sade_kalsin/tests
```

### KutAI içindeki yeri

Çeyreklik bir General Beckman cron'u onu Mr. Roboto'nun `run_bash_audit` eylemiyle çalıştırır ve raporu gönderir. Kaynak: [KutAI monorepo](https://github.com/msakirc/kutai) içinde [`packages/sade_kalsin/`](https://github.com/msakirc/kutai/tree/main/packages/sade_kalsin); paket orada geliştirilir.

### Durum ve sınırlamalar

- Bağımsız: KutAI uygulamasını import etmez; testleri yalnızca bildirilen bağımlılıklarla geçer.
- Sürüm 0.1.0, kişisel bir araştırma projesinin parçası. Windows 11 ve Python 3.10 üzerinde geliştirilip test edildi; diğer platformlar denenmedi.
- KutAI'ninki gibi bir `packages/*` + `src/*` düzeni bekler.

### Lisans

[PolyForm Strict License 1.0.0](https://github.com/msakirc/kutai/blob/main/LICENSE). Kişiler bu paketi kişisel ve ticari olmayan amaçlarla kullanabilir. Hayır kurumları, okullar, kamu araştırma kurumları ve devlet kurumları da kullanabilir. **Şirketlerin yazılı izin alması gerekir.** Kimse kodu değiştiremez ya da başkasına dağıtamaz. İzin için [GitHub üzerinden bana ulaşın](https://github.com/msakirc).
