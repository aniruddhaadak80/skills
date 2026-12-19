---
name: eda-feature-engineering
description: "Engineer point-in-time features for reliable model evaluation by keeping target encoding, imputation, scaling, aggregation, and feature selection inside leakage-safe validation boundaries. Activate this skill when building churn or lead-scoring features from mutable CRM fields, credit or fraud features from post-outcome account states, or forecasts from time-indexed inventory and sales data."
---

# Engineer features without data leakage

> Engineer point-in-time features for reliable model evaluation by keeping target encoding, imputation, scaling, aggregation, and feature selection inside leakage-safe validation boundaries. Activate this skill when building churn or lead-scoring features from mutable CRM fields, credit or fraud features from post-outcome account states, or forecasts from time-indexed inventory and sales data.

**Track:** 📊 Data Science & Analytics · **Domain:** Exploratory Analysis · **Level:** advanced · **~40 min**

**Who this is for:** Data Scientists, Analysts, Research Scientists, Product Analysts

## When to Use This Skill

Engineer point-in-time features for reliable model evaluation by keeping target encoding, imputation, scaling, aggregation, and feature selection inside leakage-safe validation boundaries. Activate this skill when building churn or lead-scoring features from mutable CRM fields, credit or fraud features from post-outcome account states, or forecasts from time-indexed inventory and sales data.
Use it whenever a matching task appears in conversation — the agent loads these instructions on demand.

## Steps

1. Write a prediction contract for every row: entity key, prediction_at, label window, and label availability. Admit source records only when their available_at timestamp is no later than prediction_at; distinguish event time from ingestion or availability time.
2. Freeze train, validation, and test boundaries before fitting any learned transformation. Use chronological cutoffs for future-facing tasks, and add a gap or purge overlapping label windows when adjacent examples can share outcome information.
3. Build aggregates with point-in-time joins and trailing windows that end before prediction_at. Verify late-arriving events, corrected records, and slowly changing dimensions against the version that was actually knowable at the cutoff.
4. Put imputers, scalers, feature selectors, and category mappings inside the model Pipeline or equivalent fold-local workflow. Fit each transformation only on the training partition of the current cross-validation fold.
5. For high-cardinality categories in IID data, use smoothed out-of-fold target encoding so rare-category estimates shrink toward the training-fold prior. With scikit-learn TargetEncoder, use fit_transform through the Pipeline for training rows; do not call fit(...).transform(...) on those same rows.
6. For temporal data, do not use random cross-fitting for target-derived features. Build past-only expanding-window encodings, and let each row use only labels that were already available before that row's prediction_at; fall back to the earlier global prior for unseen categories.
7. Scale continuous numeric features inside the fold-local Pipeline when the estimator needs it. Exclude identifiers, targets, post-outcome flags, and usually one-hot indicators; skip scaling for tree-based estimators unless a downstream component requires it.
8. Audit production source fields such as CRM lead disposition, post-default collections state, and realized inventory or sales. Confirm each value existed before the scoring or forecast cutoff, and join dimensions using effective-time and availability-time constraints.
9. Run a leakage audit for every split: assert available_at <= prediction_at, compare chronological backtests with a naive baseline, use target permutation as a negative control, and ablate suspicious features to quantify their contribution.
10. Version split definitions, feature SQL or code, cutoff semantics, encoder and scaler parameters, and point-in-time snapshots. Monitor offline-to-online feature parity and score drift after release.

## Common Pitfalls

- Calling TargetEncoder.fit(X_train, y_train).transform(X_train) produces in-sample mappings for the training rows; use cross-fitted fit_transform for IID data.
- Applying random target-encoding folds to ordered events allows later labels to inform earlier rows; use past-only expanding encodings for temporal prediction.
- Computing rolling statistics before splitting, using centered windows, or joining the latest entity state leaks information from the future.
- Fitting imputation, scaling, feature selection, or category statistics once before cross-validation contaminates every validation fold.
- Randomly placing repeated customers or accounts on both sides of a split can inflate performance when production must generalize to unseen entities or future periods.
- Checking event_time but ignoring available_at or ingestion time can expose late-arriving corrections before the model could have known them.

## Success Signals

- 0 audited feature values with available_at later than prediction_at.
- 100% of learned preprocessing and encoding steps fitted only on the current training fold.
- 100% of evaluation rows reproducible from point-in-time inputs available at their prediction cutoff.

## Commands

**Install with skills CLI**

```bash
npx skills add aniruddhaadak80/skills --skill eda-feature-engineering
```

**Install globally**

```bash
npx skills add aniruddhaadak80/skills --skill eda-feature-engineering -g
```

**Install Python feature-engineering dependencies**

```bash
python -m pip install "scikit-learn>=1.3" pandas
```

**Smoke-test cross-fitted target encoding**

```bash
python -c "from sklearn.preprocessing import TargetEncoder; import pandas as pd; X = pd.DataFrame({'segment': ['a', 'a', 'b', 'b', 'c', 'c']}); y = [0, 1, 0, 1, 1, 0]; encoder = TargetEncoder(cv=2, smooth='auto', random_state=0); encoded = encoder.fit_transform(X, y); assert encoded.shape == (6, 1); print('TargetEncoder cross-fit OK')"
```

---

Part of [aniruddhaadak80/skills](https://github.com/aniruddhaadak80/skills) · Browse all at https://skills.sh/aniruddhaad80/skills