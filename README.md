# Brazil CNPJ Registry Validator & Lookup (LGPD-Safe, PJ Only)

> **Status local:** Preparado tecnicamente e validado por testes unitários. **NÃO publicado** enquanto o bloqueio de segurança de `C:\FarmMoney\RECUPERACAO.md` estiver ativo.

On-demand mathematical validation and public legal-entity (PJ) lookup for Brazilian CNPJs using open Receita Federal mirrors (`BrasilAPI` primary, `ReceitaWS` fallback).

## LGPD & Compliance Design

* **PJ-only output by default:** returns strictly public company data (`cnpj`, `razao_social`, `nome_fantasia`, `situacao_cadastral`, `data_abertura`, `porte`, `capital_social`, `cnae_principal`, `municipio`, `uf`).
* **Zero personal data (PF):** strips `qsa` (partners), `cpf`, `email`, and personal phone numbers to minimize LGPD exposure.
* **Zero simulated data:** never generates fake CNPJs or partner names.
* **Zero Google scraping:** does not use Google Maps or Serper.dev.
* **Fair-use throttling:** capped at **25 unique CNPJs per run** with **≥ 1.0s delay** between upstream calls to respect BrasilAPI beta fair-use guidelines (no bulk/full-scan crawling).

## Pricing & Margin Model (Pay-Per-Event)

* Event: **`cnpj-looked-up` — `$0.005 USD`** per unique, mathematically valid CNPJ successfully retrieved.
* Invalid check-digits or upstream failures are **not** charged.
* Apify commission: **20%** (`$0.001`).
* Estimated compute cost (Python `urllib`, no browser): **~$0.00025/run** (amortized across batch, ~$0.00001–$0.0001/CNPJ).
* **Estimated net margin:** **~$0.0039/CNPJ (~78% net)**.
* At 100,000 billable lookups/month: **~$390/month net**.

## Deployment Note (Important)

When packaging for Apify cloud build (after security homologation), copy `sanitize_cnpj`, `format_cnpj`, `is_valid_cnpj`, `_format_brl`, `fetch_cnpj_brasilapi`, and `fetch_cnpj_receitaws` into a standalone helper module inside this directory so the Docker container does not depend on `C:\FarmMoney`.
