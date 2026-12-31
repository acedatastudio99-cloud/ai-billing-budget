# Budget AI hosting and model usage separately

<!-- adc-guide-date=2026-12-31 -->

A support assistant must stay online for 30 days, even when no one uses it. Hosting has a renewal date; the chat model has a spending meter. This guide builds a pre-purchase budget for both, then identifies what to check when either one runs out.

**Prerequisites:** Python 3.9+ and a rough estimate of daily input and output tokens. The local example needs no account, key, dependencies, or network calls. For a real purchase review, use the current service terms and model pricing, not the example rates.

## 1. Collect the two sets of numbers

- **Hosting (Period):** On the [Hermes service page](https://platform.acedata.cloud/services/hermes?lang=en&utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=ai_billing_budget_readme_product), record the offered term, checkout price, and limits. A Hermes deployment purchase covers hosting duration; it does not include model credits. Not every service offers both package types, and a Period label does not mean unlimited use.
- **Model (Usage):** On the [model pricing page](https://platform.acedata.cloud/models?lang=en&utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=ai_billing_budget_readme_pricing), record the exact model ID, the input and output rates, and the unit for each. If the rates are in Credits, use the effective conversion from the applicable package to put them in the same currency as hosting. Do not assume one Credit equals one dollar or combine rates from different packages. If you cannot verify the units or applicable rate, leave the purchase decision pending.
- **Incident buffer:** Allow for unexpected calls, such as duplicate attempts during a timeout. The buffer below applies to variable model spend only. It is an estimate, not a platform spending cap.

## 2. Run a 30-day estimate without buying anything

Save the code as `budget.py` and run `python budget.py`. Use this formula only for a model priced separately per million input and output tokens; adapt the calculation if your model uses tiers, additional meters, or another unit. The rates and hosting fee below are **fictional USD test values**, not live quotes.

```python
from decimal import Decimal as D
from decimal import ROUND_CEILING

MILLION = D("1000000")
DAYS = 30
HOSTING_USD = D("20.00")
INPUT_PER_MILLION = D("2.00")
OUTPUT_PER_MILLION = D("8.00")
INCIDENT_BUFFER = D("0.25")
BUDGET_USD = D("30.00")


def estimate(input_per_day, output_per_day):
    model = DAYS * (
        D(input_per_day) * INPUT_PER_MILLION
        + D(output_per_day) * OUTPUT_PER_MILLION
    ) / MILLION
    reserve = model * INCIDENT_BUFFER
    total = (HOSTING_USD + model + reserve).quantize(D("0.01"), rounding=ROUND_CEILING)
    decision = "within budget" if total <= BUDGET_USD else "over budget"
    return f"model=${model:.2f} reserve=${reserve:.2f} total=${total:.2f} ({decision})"


print("Normal:", estimate(20_000, 5_000))
print("Busy:  ", estimate(200_000, 50_000))
```

Expected output:

```text
Normal: model=$2.40 reserve=$0.60 total=$23.00 (within budget)
Busy:   model=$24.00 reserve=$6.00 total=$50.00 (over budget)
```

The hosting fee is identical in both scenarios. The busy case makes the model budget the limiting factor. Add separately billed tools, storage, or other charges before approving a real purchase. Where the model requires prepaid packages, compare the estimated consumption with the cash needed for those packages and any credits likely to expire unused.

## 3. Set two alerts before going live

| What to check | What to do if it fails |
| --- | --- |
| Hosting expiration in [Applications](https://platform.acedata.cloud/console/applications?lang=en&utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=ai_billing_budget_readme_product) | Assign a renewal owner and set a reminder before expiry. Check the service's grace period and export needed data before reclamation. |
| Model use and errors in [Usage History](https://platform.acedata.cloud/console/usages?lang=en&utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=ai_billing_budget_readme_product) | Review application and credential usage. Apply app-side request limits or reduce optional work before depletion; compare observed spend with your estimate. |
| Application balance is null or global fallback is unclear | Treat a null `remaining_amount` as unknown, not as zero or unlimited. For eligible Usage applications, inspect the saved `allow_consume_global` setting. Period applications cannot use that fallback. |
| The Hermes dashboard loads but chat fails | Check whether a model is configured, whether its credential is authorized, and whether its model balance or limits permit the call. A dashboard password is not a model API key. |

## Sources

- [Ace Data Cloud: Usage-Based vs. Subscription Pricing for AI Infrastructure](https://platform.acedata.cloud/blog/usage-vs-period-ai-infrastructure-applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=ai_billing_budget_readme_source_blog) — Application types, package fields, balance fallback, and failure modes.
- [Ace Data Cloud: Hermes Agent Managed Deployment Guide](https://platform.acedata.cloud/documents/hermes-managed-deployment-integration?lang=en&utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=ai_billing_budget_readme_docs) — hosting purchase, renewal, and separate model credentials and billing.
