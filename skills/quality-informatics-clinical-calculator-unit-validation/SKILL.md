---
name: quality-informatics-clinical-calculator-unit-validation
description: "Prevent silent tenfold errors by checking SI versus US units, physiological bounds, and exclusions before running clinical calculators."
---
# Verify units and bounds before clinical scoring

> Prevent silent tenfold errors by checking SI versus US units, physiological bounds, and exclusions before running clinical calculators.

**Track:** 🏥 Healthcare & Clinical · **Domain:** Quality & Informatics · **Level:** foundation · **~15 min**

**Who this is for:** Nurses, Physicians, Clinical Managers, Health Informaticists

## When to Use This Skill

Prevent silent tenfold errors by checking SI versus US units, physiological bounds, and exclusions before running clinical calculators.
Use it whenever a matching task appears in conversation — the agent loads these instructions on demand.

## Steps

1. Confirm measurement system (US vs SI) for every lab input — serum creatinine (mg/dL vs umol/L), glucose (mg/dL vs mmol/L), and bilirubin differ by 10x to 88x
2. Check the exact assay variant required (total vs ionized calcium, actual vs ideal body weight for Cockcroft-Gault, measured vs corrected sodium)
3. Validate physiological plausibility against reference bounds and refuse to guess or extrapolate missing parameters
4. Screen formula exclusions before scoring: steady-state renal equations fail in acute kidney injury, pediatrics, amputees, and pregnancy
5. Record formula methodology name, exact numeric inputs, and unit conversions alongside any computed triage output
6. Strip patient identifiers before invoking external scoring tools and gate results as clinician-verified decision support

## Common Pitfalls

- Passing umol/L creatinine directly into a mg/dL equation and flagging normal kidneys as stage 5 renal failure
- Applying outpatient steady-state eGFR formulas to rapidly changing inpatient serum creatinine values

## Commands

**Install with skills CLI**
```bash
npx skills add aniruddhaadak80/skills --skill quality-informatics-clinical-calculator-unit-validation
```

**Install globally**
```bash
npx skills add aniruddhaadak80/skills --skill quality-informatics-clinical-calculator-unit-validation -g
```

---

Part of [aniruddhaadak80/skills](https://github.com/aniruddhaadak80/skills) · Browse all at https://skills.sh/aniruddhaadak80/skills