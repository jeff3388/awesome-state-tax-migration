# Awesome State Tax Migration [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of formulas, domicile rules, official state tax resources, and analysis frameworks for evaluating the tax impact of relocating between US states — with a focus on high-income earners and remote workers.

**Legal Disclaimer**: State tax residency and domicile rules are highly fact-specific and enforced aggressively by high-tax states (especially California and New York). This repository provides educational frameworks only — not legal or tax advice. Always consult a state tax attorney or CPA before establishing residency in a new state, especially if you have significant income or assets. Nothing here constitutes legal or tax advice.

_Last reviewed: April 2026 | Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md)_

---

## Why State Tax Migration Is Complicated

Moving to a lower-tax state sounds simple — but high-tax states have developed sophisticated enforcement mechanisms to continue taxing former residents. Key complications:

- **California's "long-arm" tax jurisdiction**: California will audit high-income departing residents and challenge domicile changes for 3-10+ years
- **New York's "statutory residency" rule**: Spending 183+ days in NY + maintaining a "permanent place of abode" = NY tax on all income, regardless of domicile
- **Income sourcing rules**: Income earned from CA/NY sources may still be taxed by those states even after you move
- **Remote work creates nexus**: Working remotely for a company headquartered in your former state may trigger tax obligations

This repo focuses on **calculable frameworks and official resources** — not specific strategies, which require professional legal advice.

---

## Contents

- [No-Income-Tax States Reference](#no-income-tax-states-reference)
- [State Income Tax Comparison Model](#state-income-tax-comparison-model)
- [Domicile vs. Residency: Legal Distinction](#domicile-vs-residency-legal-distinction)
- [California Departure: What to Expect](#california-departure-what-to-expect)
- [New York Statutory Residency Trap](#new-york-statutory-residency-trap)
- [Income Sourcing Rules](#income-sourcing-rules)
- [Days-Tracking Framework](#days-tracking-framework)
- [Net Migration & Tax Climate Data](#net-migration--tax-climate-data)
- [Official State Tax Agency Resources](#official-state-tax-agency-resources)
- [Research & Tools](#research--tools)

---

## No-Income-Tax States Reference

Nine states levy no individual income tax on wages (as of 2026):

| State | Notes |
|-------|-------|
| Alaska | No income tax, no state sales tax. Oil dividend (PFD) paid to residents. |
| Florida | No income tax. Homestead exemption reduces property tax. |
| Nevada | No income tax. Higher sales tax (6.85% base). |
| New Hampshire | No income tax on wages (taxes interest/dividends above $2,400 — phasing out) |
| South Dakota | No income tax. Low property tax. |
| Tennessee | No income tax on wages (eliminated dividend tax 2021) |
| Texas | No income tax. High property taxes (2–3% effective). |
| Washington | No income tax on wages (capital gains tax 7% above $250k enacted 2023) |
| Wyoming | No income tax. Low overall tax burden. |

**Important**: No income tax ≠ no taxes. Property tax, sales tax, and cost-of-living differences significantly affect total financial picture.

---

## State Income Tax Comparison Model

```python
# 2026 top marginal state income tax rates (approximate — verify with state revenue agency)
STATE_TOP_RATES = {
    "CA": 0.133,  # + 1% Mental Health surcharge on income > $1M
    "NY": 0.1090, # NYC residents add ~3.876% city tax
    "NJ": 0.1075,
    "OR": 0.099,
    "MN": 0.0985,
    "MA": 0.09,   # 4% surtax on income > $1M (Millionaire's Tax)
    "IL": 0.0495, # Flat rate
    "WA": 0.07,   # Capital gains only (wages: 0%)
    "TX": 0.0,
    "FL": 0.0,
    "NV": 0.0,
    "WY": 0.0,
    "SD": 0.0,
    "TN": 0.0,
    "AK": 0.0,
    "NH": 0.0,    # No wage income tax
}

def state_income_tax_estimate(
    taxable_income: float,
    state: str,
    include_local_tax: bool = False,
    local_rate: float = 0.0,  # e.g., NYC 3.876%
) -> dict:
    """
    Rough estimate of state income tax. SIMPLIFIED — actual tax uses
    graduated brackets which vary significantly by state.
    Use only for high-level comparison; verify with each state's tax calculator.
    """
    top_rate = STATE_TOP_RATES.get(state.upper(), None)
    if top_rate is None:
        return {"error": f"State {state} not in database. Add it or use state tax agency calculator."}

    # Very rough estimate using top rate as blended approximation for high earners
    # For accurate calculation, use each state's actual bracket tables
    estimated_state_tax = taxable_income * top_rate * 0.85  # Rough effective rate discount
    local_tax = taxable_income * local_rate if include_local_tax else 0

    return {
        "state": state.upper(),
        "top_marginal_rate": f"{top_rate:.1%}",
        "estimated_state_tax": round(estimated_state_tax, 0),
        "local_tax": round(local_tax, 0),
        "total_state_local_tax": round(estimated_state_tax + local_tax, 0),
        "warning": "This is a rough estimate. Use state-specific bracket tables or tax agency calculators for accuracy.",
    }

def migration_tax_savings_estimate(
    taxable_income: float,
    origin_state: str,
    destination_state: str,
    include_nyc_tax: bool = False,
) -> dict:
    """
    Estimate annual state income tax savings from relocating.
    """
    origin = state_income_tax_estimate(taxable_income, origin_state,
                                        include_local_tax=include_nyc_tax,
                                        local_rate=0.03876 if include_nyc_tax else 0)
    destination = state_income_tax_estimate(taxable_income, destination_state)

    savings = origin["total_state_local_tax"] - destination["total_state_local_tax"]

    return {
        "income": taxable_income,
        "origin_state_tax": origin["total_state_local_tax"],
        "destination_state_tax": destination["total_state_local_tax"],
        "estimated_annual_savings": round(savings, 0),
        "10_year_tax_savings_nominal": round(savings * 10, 0),
        "critical_caveat": (
            "Does NOT account for: (1) domicile establishment costs, (2) income sourcing rules, "
            "(3) California/New York audit risk, (4) property tax differences, "
            "(5) cost-of-living differences. Consult a state tax attorney."
        ),
    }

# $500k income, California to Florida
result = migration_tax_savings_estimate(500000, "CA", "FL")
for k, v in result.items():
    print(f"{k}: {v}")
```

---

## Domicile vs. Residency: Legal Distinction

**Domicile** = your permanent home; the place you intend to return to after absences. You can only have one domicile.

**Residency** = a state's statutory definition, which may differ from domicile. You can be a "resident" for tax purposes in multiple states simultaneously.

### Factors States Consider for Domicile

| Factor | Weight |
|--------|--------|
| Location of principal residence ("closest and dearest") | High |
| Where you sleep most nights | High |
| Location of business interests | High |
| Location of bank accounts, investments | Medium |
| Where your family lives | Medium |
| Where your doctor, dentist, attorney are | Medium |
| Location of your valuables, heirlooms, safe deposit box | Medium |
| Where you are registered to vote | Medium |
| State on your driver's license | Medium |
| Where you file for homestead exemption | Medium |
| Community involvement, club memberships | Low |

**Key insight**: Courts look at the **totality of facts**, not any single factor. A California driver's license when you claim to be a Florida resident is a red flag — but it alone doesn't determine domicile.

---

## California Departure: What to Expect

California is the most aggressive state at auditing departing high-income residents.

### California's Part-Year Residency Rules

- Residents pay CA tax on **all income** (worldwide)
- Non-residents pay CA tax on **California-source income only**
- The date of domicile change is critical — all income before that date is taxable in CA

### Common California Audit Triggers for Departing Residents

1. Continuing to work for a California employer (income sourced to CA)
2. Maintaining a California residence (owned or rented)
3. Keeping a California driver's license or vehicle registration
4. Continuing to use California professional services (attorney, CPA, doctor)
5. California business interests (LLC membership, board seats)
6. Social ties remaining in California
7. Returning to California frequently (trips for family, vacation)

### California's "Safe Harbor" — Not a Thing

California has **no formal safe harbor** on the number of days you can spend in California as a non-resident without triggering audit. However, keeping visits **under 45 days** per year is a common practical guideline — not a legal rule.

- [CA FTB Publication 1005 — Franchise Tax Board Residency Guidelines](https://www.ftb.ca.gov/forms/misc/1005.html)
- [CA FTB Form 3840 — California Multi-State Partnership](https://www.ftb.ca.gov/)
- [CA FTB Residency and Domicile Audit](https://www.ftb.ca.gov/file/business/audit/index.html)

---

## New York Statutory Residency Trap

New York applies two separate residency tests:

**Test 1: Domicile** — If NY is your domicile, you pay NY tax on all income.

**Test 2: Statutory Residency** — Even if your domicile is elsewhere, if you:
- Maintain a "permanent place of abode" in NY (apartment, owned home — even a room in a relative's home), AND
- Spend more than **183 days** in NY in the tax year

→ You are a NY "statutory resident" and pay NY tax on **all worldwide income**.

```python
def ny_statutory_residency_check(
    days_in_ny: int,
    has_permanent_place_of_abode_in_ny: bool,
    ny_domicile: bool,
) -> dict:
    """
    Determine New York statutory residency status.
    183-day test + permanent place of abode = full NY tax on all income.
    """
    if ny_domicile:
        return {
            "ny_resident": True,
            "basis": "Domicile",
            "tax_exposure": "All worldwide income subject to NY tax",
        }

    statutory_resident = has_permanent_place_of_abode_in_ny and days_in_ny > 183

    return {
        "ny_statutory_resident": statutory_resident,
        "days_in_ny": days_in_ny,
        "has_permanent_place_of_abode": has_permanent_place_of_abode_in_ny,
        "basis": "Statutory Residency" if statutory_resident else "Non-Resident",
        "tax_exposure": "All worldwide income" if statutory_resident else "NY-source income only",
        "warning": (
            "NY counts partial days as full days. Business travel, medical visits, "
            "even passing through NY counts. Keep contemporaneous records."
        ) if has_permanent_place_of_abode_in_ny else None,
    }

# Hedge fund manager who moved to Florida but kept NYC apartment
result = ny_statutory_residency_check(190, True, False)
for k, v in result.items():
    print(f"{k}: {v}")
# ny_statutory_resident: True → All worldwide income subject to NY tax
```

- [NY Tax Department — Resident and Nonresident Aliens](https://www.tax.ny.gov/pit/file/who_must_file_new_york_state_tax_return.htm)
- [NY Tax Bulletin IT-690 — Statutory Residency](https://www.tax.ny.gov/pdf/publications/income/pub685.pdf)

---

## Income Sourcing Rules

Even after establishing domicile in a new state, certain income may still be taxed by your former state:

| Income Type | Typically Sourced To |
|-------------|---------------------|
| W-2 wages (remote work) | Where the work was physically performed |
| CA S-Corp / LLC income | California (if business is in CA) |
| CA rental income | California always |
| CA real estate sale gains | California always |
| Stock options / RSUs from CA employer | Allocated to CA based on grant-to-vest period worked in CA |
| Pension from CA employer | Federally exempt from CA tax after departure (HEART Act) |

### RSU / Stock Option Sourcing (California)

California uses an **allocation method** for RSUs and stock options:

```
CA-taxable portion of RSU income = 
    (Days worked in CA from grant date to vest date) / (Total days from grant to vest)
    × FMV at vesting
```

```python
def rsu_ca_sourcing(
    fmv_at_vest: float,
    total_shares_vested: int,
    total_grant_to_vest_days: int,
    days_worked_in_ca_during_period: int,
) -> dict:
    """
    Calculate California-sourced income from RSU vesting after leaving CA.
    This income is taxable in CA even after you've established FL/TX domicile.
    """
    ca_allocation_ratio = days_worked_in_ca_during_period / total_grant_to_vest_days
    total_income = fmv_at_vest * total_shares_vested
    ca_taxable_income = total_income * ca_allocation_ratio

    return {
        "total_rsu_income": round(total_income, 0),
        "ca_allocation_ratio": f"{ca_allocation_ratio:.1%}",
        "ca_taxable_income": round(ca_taxable_income, 0),
        "non_ca_income": round(total_income - ca_taxable_income, 0),
        "note": "CA FTB tracks this aggressively. File CA non-resident return for CA-sourced income.",
    }

# $200/share × 1000 shares, worked in CA 3 of 4 years during vesting period
result = rsu_ca_sourcing(200, 1000, 1460, 1095)
for k, v in result.items():
    print(f"{k}: {v}")
```

---

## Days-Tracking Framework

Maintaining a contemporaneous days log is essential for anyone subject to California or New York audit.

### Minimum Documentation Best Practices

```python
from datetime import date, timedelta

def days_tracker_summary(day_records: list[dict]) -> dict:
    """
    Analyze a log of daily location records.
    Each record: {"date": "2026-01-15", "state": "CA", "reason": "client meeting"}

    Returns days by state for tax year.
    """
    from collections import Counter
    state_counts = Counter(record["state"] for record in day_records)
    total_days = len(day_records)
    ca_days = state_counts.get("CA", 0)
    ny_days = state_counts.get("NY", 0)

    warnings = []
    if ca_days > 45:
        warnings.append(f"⚠️ {ca_days} days in CA — elevated audit risk. Consult CA tax attorney.")
    if ny_days > 183:
        warnings.append(f"⚠️ {ny_days} days in NY — may trigger statutory residency if you have NY abode.")

    return {
        "total_days_tracked": total_days,
        "days_by_state": dict(state_counts),
        "ca_days": ca_days,
        "ny_days": ny_days,
        "warnings": warnings,
        "note": "Keep supporting evidence: credit card receipts, hotel records, flight records, cell phone records.",
    }
```

**Documentation to keep** (IRS and state tax agencies can request):
- Credit card statements (location evidence)
- Hotel and Airbnb receipts
- Flight records, boarding passes
- Cell phone location data (extractable in audits)
- Calendar entries with location
- EZ-Pass / toll records

---

## Net Migration & Tax Climate Data

- [US Census Bureau — State-to-State Migration Flows](https://www.census.gov/topics/population/migration/data/tables.html) — Annual migration data by state pair
- [IRS Statistics of Income — Migration Data](https://www.irs.gov/statistics/soi-tax-stats-migration-data) — Income migration between states (taxpayer-level data)
- [Tax Foundation — State Business Tax Climate Index](https://taxfoundation.org/research/all/state/2026-state-business-tax-climate-index/) — Annual ranking of state tax competitiveness
- [Tax Foundation — State Individual Income Tax Rates](https://taxfoundation.org/research/all/state/state-income-tax-rates-2026/) — Current rates, brackets, and deductions for all 50 states
- [ITEP State Tax Comparisons](https://itep.org/whopays/) — Distributional analysis by income group

---

## Official State Tax Agency Resources

- [California FTB Residency Determination](https://www.ftb.ca.gov/file/personal/residency-status/index.html) — Official CA guidance
- [New York DTF — Residency Rules](https://www.tax.ny.gov/pit/file/who_must_file_new_york_state_tax_return.htm)
- [Florida DOR — No Income Tax Confirmation](https://floridarevenue.com/taxes/taxesfees/Pages/beverage.aspx) — Florida has no income tax; registration steps for new residents
- [Texas Comptroller — No Income Tax](https://comptroller.texas.gov/taxes/property-tax/) — Texas property tax information (relevant trade-off)

---

## Research & Tools

- [Wolters Kluwer State Tax Guide](https://www.wolterskluwer.com/) — Professional-grade multistate tax research
- [Bloomberg Tax State Tax Analyzer](https://www.bloombergtax.com/) — Commercial tool used by CPAs
- [Tax Foundation Interactive Map](https://taxfoundation.org/taxedu/tools/state-income-tax-rates/) — Visual state income tax comparison
- [SmartAsset State Income Tax Calculator](https://smartasset.com/taxes/income-taxes) — Quick state-by-state comparison (use as starting point only)

For state-by-state after-tax income calculations across different salary levels, [TaxLogic.cc](https://taxlogic.cc) provides free calculators covering all 50 US states — useful for modeling take-home pay at your target income in your destination state.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). State tax laws change frequently — especially sourcing rules and residency enforcement policies. Always include state, year, and official citation for any legal claim.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
