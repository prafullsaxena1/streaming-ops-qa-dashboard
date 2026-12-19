# Tableau Calculated Fields — Streaming Content Ops: Data Quality Audit & Global Mix Story

### 1. Is_Remediated

Binary indicator for QA audit aggregation and remediation rate KPIs.

```tableau
IF [qa_remediation_flag] <> 'Clean' THEN 1 ELSE 0 END
```

### 2. Remediation_Rate_Pct

Percentage of titles modified by the Python cleaning pipeline.

```tableau
SUM([Is_Remediated]) / COUNTD([title_id])
```

### 3. Content_Type_Filter

Connects the interactive content type parameter across both story tabs.

```tableau
[P_ContentType] = 'All' OR [content_type] = [P_ContentType]
```

### 4. Duration_Bucket

Groups standardized durations for executive portfolio mix storytelling.

```tableau
IF [duration_mins] < 45 THEN 'Short (<45m)' ELSEIF [duration_mins] <= 105 THEN 'Standard (45-105m)' ELSE 'Feature (>105m)' END
```
