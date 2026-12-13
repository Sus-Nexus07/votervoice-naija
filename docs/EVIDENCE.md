# VoterVoice Naija — Preliminary Integration Evidence (`G7`)

> **Branches merged into `tmp/integration` (`~/vv-work/integration` from `origin/develop` `36fc62e`):**
> `fix/hausa-pvc-markers` (`52de574`), `feat/retrieval-recall` (`44880cf`), `fix/ui-disclaimer` (`64b1c28`), `fix/backend-hardening` (`155d117`). Zero merge conflicts.
>
> **Private holdout (`final_test.csv`):** **NOT YET MEASURED** (awaiting `"FINAL RUN"` instruction).

## 1. `pytest backend/tests -q -rs`
```text
SKIPPED [1] ../../vv-work/integration/backend/tests/test_redis_session.py:73: Live Redis daemon not connected (running in fallback mode)
2 failed, 119 passed, 1 skipped, 1 warning in 17.23s
```
- **2 failures:** `test_near_miss_and_unrelated_calibration_rows_still_refuse` failed on `C066` (`pcm`, `"Who dey count di vote for collation centre?"`) and `C072` (`ha`, `"Shin ana aika sakamako ta intanet?"`) because `feat/retrieval-recall` set default `SIMILARITY_THRESHOLD=0.45`, where those 2 `near_miss` rows score `0.4873` and `0.5750` (`10%` `near_miss` false-accept). At `0.60` (or `0.65`), both return `fallback=True`.

## 2. `pip-audit -r backend/requirements.txt`
```text
No known vulnerabilities found
```

## 3. `check_contract.py` (localhost `127.0.0.1:8000` & `:8001`, throwaway secret)
```text
PASS ussd_token text='' status=200 prefix=CON septets=61
PASS ussd_token text='1' status=200 prefix=CON septets=75
PASS ussd_token text='1*2' status=200 prefix=END septets=77
PASS ussd_token text='9' status=200 prefix=CON septets=66
PASS ussd_token text='9*1' status=200 prefix=CON septets=75
PASS ussd_token text='9*1*8*2' status=200 prefix=END septets=77
PASS ussd_token text='1*2*3' status=200 prefix=END septets=107
PASS simulator text='' status=200 prefix=CON septets=61
PASS simulator text='1' status=200 prefix=CON septets=75
PASS simulator text='1*2' status=200 prefix=END septets=77
PASS simulator text='9' status=200 prefix=CON septets=66
PASS simulator text='9*1' status=200 prefix=CON septets=75
PASS simulator text='9*1*8*2' status=200 prefix=END septets=77
PASS simulator text='1*2*3' status=200 prefix=END septets=107
PASS invalid_input_recovery (9*1*8*2 -> END 2:30pm)
PASS session_isolation (iso-b -> CON Welcome)
PASS simulator_rate_limit (throttled at request #31)
PASS unset_webhook_secret_rejected (status=401)
PASS no_raw_phone_in_logs
ALL CONTRACT CHECKS PASSED
```

## 4. `calibrate_threshold.py` (Leave-One-Out on `calibration.csv`)
```text
in_scope           n=45 min=0.2076 med=0.5042 max=1.0000
misinformation_pvc n= 9 min=0.3074 med=0.5426 max=0.6530
near_miss          n=20 min=0.0125 med=0.2905 max=0.5750
unrelated          n=10 min=0.0000 med=0.1232 max=0.2445
- Threshold 0.45: in_scope top-1=60.0% (en 80%, pcm 73%, ha 27%), wrong=0.0%, false_fb=40.0%, near_miss_fa=10.0%, unrelated_fa=0.0%.
- Strict (0% FA): 0.60 -> top-1=31.1%, false_fb=68.9%, fa=0.0%.
- Balanced (<=5% FA): 0.50 -> top-1=53.3%, false_fb=46.7%, fa=3.3%.
- Note: 90% top-1 target is NOT met on leave-one-out author-written queries.
```

## 5. `score_eval.py` on `calibration.csv` (`SIMILARITY_THRESHOLD=0.45`, live `/api/query`)
```text
=== Accuracy by Language ===
  en: 29/29 (100.0%)
  ha: 26/27 (96.3%)
  pcm: 27/28 (96.4%)
=== Accuracy by Category ===
  in_scope: 45/45 (100.0%)
  misinformation_pvc: 9/9 (100.0%)
  near_miss: 18/20 (90.0%)
  unrelated: 10/10 (100.0%)
Latency ms: p50=0.77 p95=1.40
=== Wrong or Flagged Rows (2) ===
  ('C066', 'pcm', 'near_miss', 'FALLBACK', 'open_count_ec8a', False, 0.4873, 'FAIL')
  ('C072', 'ha', 'near_miss', 'FALLBACK', 'open_count_ec8a', False, 0.575, 'FAIL')
```
*(Note: `in_scope` is 45/45 here only because `query_examples.csv` contains those calibration queries; leave-one-out `60.0%` is the non-leaking estimate.)*
