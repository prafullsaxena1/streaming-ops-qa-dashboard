# Tableau Public Blueprint: Streaming Content Ops: Data Quality Audit & Global Mix Story

Interactive two-tab Tableau Public story pairing automated metadata remediation KPIs (before vs. after cleaning) with a global choropleth map and genre release timeline.

## SEO Keywords
Data Cleaning, Python ETL, Tableau Story, Streaming Analytics, Data Quality

## KPI Cards (Top Band)
- **Total Catalog Titles**: `COUNTD([title_id])` (Reconciles 1:1 with Python QA gate row count)
- **Clean First-Pass Rate**: `SUM(IIF([qa_remediation_flag] = 'Clean', 1, 0)) / COUNTD([title_id])` (Target >= 65% pre-remediation baseline)
- **Post-ETL Completeness**: `1 - (SUM(IIF(ISNULL([duration_mins]) OR ISNULL([country_clean]), 1, 0)) / COUNTD([title_id]))` (Target 100.0% post-pipeline SLA)
- **Avg Standardized Duration**: `AVG([duration_mins])` (Filterable by Movie vs. TV Show episode)

## Dashboard Layout
1. Top Banner: Executive title, subtitle, and filter bar (Release Year, Content Type, Country).
2. Tab 1 (Story Point 1 - Data Quality Audit): 4 KPI summary cards across the top, stacked bar chart comparing Clean vs. Remediated records by Content Type, and horizontal breakdown of QA Remediation Flags.
3. Tab 2 (Story Point 2 - Portfolio Mix & Velocity): Choropleth world map of titles by country_clean, dual-axis area/line timeline of release velocity by year and content type, and genre mix treemap.
4. Footer: Data source disclosure noting 100% synthetic dataset, WCAG AA palette compliance, and link to GitHub QA script.

## Interactive Parameters
- P_ContentType: String list ('All', 'Movie', 'TV Show') to toggle KPIs and timeline.
- P_FocusYear: Integer range (2020 to 2024) highlighting release velocity cohorts.
- P_MetricToggle: String list ('Title Count', 'Remediation Rate %') for dynamic map coloring.

## Story Points
1. 1. Why Raw Catalog Data Breaks BI: Missing directors on TV series and mixed duration formats silently skew KPIs.
2. 2. Before vs. After QA Remediation: Python ETL rules bring post-pipeline completeness to 100% with full audit flags.
3. 3. Global Release Velocity: 2023-2024 expansion across North America, Europe, APAC, and LATAM markets.
4. 4. Genre & Format Mix: Balancing short-form episodic series against feature-length drama and action.

## Accessibility & Alt Text
- Color contrast target: WCAG AA 4.5:1+ (use `tableau/Preferences.tps`)
- Screen-reader alt text: Two-tab Tableau Public dashboard showing streaming catalog data quality audit KPIs, remediation flag breakdown, world choropleth map of releases, and genre velocity timeline in high-contrast blue, teal, slate, and amber.

## Upload Steps to Tableau Public
1. Open Tableau Public Desktop and connect to streaming_ops_catalog.csv as a Text File.
2. Verify duration_mins and release_year are numeric and country_clean has Geographic Role set to Country/Region.
3. Create the three parameters and four calculated fields from the blueprint.
4. Build Tab 1 (Data Quality Audit) and Tab 2 (Portfolio Mix & Velocity) worksheets, then assemble into a 1280x800 Story.
5. Apply the WCAG AA hex palette, add alt text in caption/accessibility settings, and publish to Tableau Public.
