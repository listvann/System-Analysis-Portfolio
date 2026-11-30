# SQL Queries: Data Quality, TAT & Lab Operations

A few PostgreSQL queries on top of our LIS schema (`Orders`, `Order_Items`, `Samples`, `Results`, `Reagent_Lots`, `Container_Routing`). They focus on practical lab and BSA checks: catching orders stuck before sample registration, tracking real turnaround time (TAT) from collection to sign-off, spotting incomplete orders, and watching reagent lot burn rates and rejects.

## 1. Data Quality: Stuck Orders & Missing Validated Results

Two checks for everyday data hygiene:
1. Orders still in `NEW` or `IN_PROGRESS` more than 4 hours after `collection_datetime` with no rows in `Samples`.
2. Orders already marked `COMPLETED` where an ordered test in `Order_Items` has no `VALIDATED` row in `Results`.

```sql
-- 1.1 Orders > 4h past collection with no registered samples
SELECT
    o.iln,
    o.inz,
    o.order_status,
    o.collection_datetime,
    ROUND(EXTRACT(EPOCH FROM (NOW() - o.collection_datetime)) / 3600.0, 1) AS hours_since_collection
FROM Orders o
LEFT JOIN Samples s ON s.iln = o.iln
WHERE s.barcode IS NULL
  AND o.order_status IN ('NEW', 'IN_PROGRESS')
  AND o.collection_datetime < NOW() - INTERVAL '4 hours'
ORDER BY o.collection_datetime ASC;

-- 1.2 COMPLETED orders missing a VALIDATED result for an ordered test
SELECT
    o.iln,
    oi.test_code AS ordered_test,
    r.result_id,
    r.test_status
FROM Orders o
JOIN Order_Items oi ON oi.iln = o.iln
LEFT JOIN Samples s ON s.iln = o.iln
LEFT JOIN Results r
       ON r.barcode = s.barcode
      AND r.test_code = oi.test_code
      AND r.test_status = 'VALIDATED'
WHERE o.order_status = 'COMPLETED'
  AND r.result_id IS NULL;
```

## 2. TAT & SLA Compliance by Department

Measures elapsed time from sample collection (`Orders.collection_datetime`) to result validation (`Results.validated_at`) by department (`Container_Routing.department`). Includes both average and median (`PERCENTILE_CONT(0.5)`) so occasional late runs don't distort the picture, plus the share finished within 240 minutes.

```sql
WITH test_tat AS (
    SELECT
        cr.department,
        r.test_code,
        EXTRACT(EPOCH FROM (r.validated_at - o.collection_datetime)) / 60.0 AS tat_minutes
    FROM Results r
    JOIN Samples s ON s.barcode = r.barcode
    JOIN Orders o ON o.iln = s.iln
    JOIN Container_Routing cr ON cr.container_code = s.container_code
    WHERE r.test_status = 'VALIDATED'
      AND r.validated_at IS NOT NULL
      AND o.collection_datetime >= NOW() - INTERVAL '7 days'
)
SELECT
    department,
    test_code,
    COUNT(*) AS validated_cnt,
    ROUND(AVG(tat_minutes)::NUMERIC, 1) AS avg_tat_min,
    ROUND(PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY tat_minutes)::NUMERIC, 1) AS median_tat_min,
    ROUND(
        AVG(CASE WHEN tat_minutes <= 240 THEN 100.0 ELSE 0.0 END)::NUMERIC,
        1
    ) AS sla_240m_pct
FROM test_tat
GROUP BY department, test_code
ORDER BY sla_240m_pct ASC, validated_cnt DESC;
```

## 3. Reagent Lots: Remaining Capacity & Rejection Rate

Tracks remaining test count (`Reagent_Lots.remaining_tests`), total runs, and `REJECTED` result share per lot so lab leads can spot stock shortages or batch issues early.

```sql
SELECT
    rl.lot_id,
    rl.test_code,
    rl.lot_number,
    rl.remaining_tests,
    COUNT(r.result_id) AS total_runs,
    COUNT(*) FILTER (WHERE r.test_status = 'VALIDATED') AS validated_runs,
    COUNT(*) FILTER (WHERE r.test_status = 'REJECTED') AS rejected_runs,
    ROUND(
        COALESCE(
            COUNT(*) FILTER (WHERE r.test_status = 'REJECTED')::NUMERIC
            / NULLIF(COUNT(r.result_id), 0) * 100.0,
            0
        ),
        1
    ) AS rejection_rate_pct
FROM Reagent_Lots rl
LEFT JOIN Results r ON r.lot_id = rl.lot_id
GROUP BY rl.lot_id, rl.test_code, rl.lot_number, rl.remaining_tests
ORDER BY rl.remaining_tests ASC, rejection_rate_pct DESC;
```

## 4. 30-Day Daily Summary: Validated Volume & Sample Rejects

Daily rollup of validated tests, day-over-day change (`LAG`), and share of `REJECTED` samples.

```sql
WITH daily_results AS (
    SELECT
        DATE_TRUNC('day', validated_at)::DATE AS report_date,
        COUNT(*) AS validated_tests
    FROM Results
    WHERE test_status = 'VALIDATED'
      AND validated_at >= NOW() - INTERVAL '30 days'
    GROUP BY 1
),
daily_samples AS (
    SELECT
        DATE_TRUNC('day', o.collection_datetime)::DATE AS report_date,
        COUNT(s.barcode) AS total_samples,
        COUNT(*) FILTER (WHERE s.status = 'REJECTED') AS rejected_samples
    FROM Orders o
    JOIN Samples s ON s.iln = o.iln
    WHERE o.collection_datetime >= NOW() - INTERVAL '30 days'
    GROUP BY 1
)
SELECT
    dr.report_date,
    dr.validated_tests,
    dr.validated_tests - LAG(dr.validated_tests) OVER (ORDER BY dr.report_date) AS diff_vs_prev_day,
    COALESCE(ds.total_samples, 0) AS total_samples,
    COALESCE(ds.rejected_samples, 0) AS rejected_samples,
    ROUND(
        COALESCE(ds.rejected_samples::NUMERIC / NULLIF(ds.total_samples, 0) * 100.0, 0),
        1
    ) AS sample_reject_pct
FROM daily_results dr
LEFT JOIN daily_samples ds ON ds.report_date = dr.report_date
ORDER BY dr.report_date DESC;
```
