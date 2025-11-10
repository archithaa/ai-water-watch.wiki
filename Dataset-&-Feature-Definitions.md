The data was synthetically generated for demonstration purposes and feature engineered 5 states in the US.

According to reports, these five have both notable data-center activity and material water stress risks:

1. **Arizona** - local regulators (e.g., Tucson) moved to restrict water-intensive cooling for data centers; Microsoft and others have active AZ footprints amid long-term drought. 
[The Nevada Independent](https://thenevadaindependent.com/article/opinion-two-nevada-data-center-developers-settle-in-for-a-long-legal-fight-for-ai-profits?)

2. **Texas** - rapid hyperscale buildout (Meta, others) with reported multi-million-gallon demands in Central Texas. 
[nevadaappeal.com](https://www.nevadaappeal.com/news/2025/sep/16/tahoe-reno-industrial-center-data-center-says-its-reduced-water-usage-to-a-relative-trickle/?)

3. **Utah** - growth near the Great Salt Lake basin, where water scarcity is a persistent policy concern. 
[Drought.gov](https://www.drought.gov/location/Reno%2C%20NV?)

4. **Nevada** - Tahoe-Reno Industrial Center hosts major campuses (e.g., Switch); water rights and drought constraints are ongoing policy topics. 
[kdnk.org](https://www.kdnk.org/mountain-west-news-bureau/2025-10-23/how-the-demand-for-power-and-data-centers-impact-the-american-west-pt-2?)

5. **California** - heavy concentration of facilities (Bay Area), layered with historic drought exposure and local water/energy constraints. 
[Switch](https://www.switch.com/water-as-a-key-consideration-for-sustainable-data-centers/?)

Broader context: multiple analyses note AI/data-center buildouts increasingly sit in drought-prone regions, amplifying risk. 
[kunr.org](https://www.kunr.org/local-stories/2025-06-02/ai-data-centers-growing-drought-stricken-mountain-west-analysis?)

&nbsp;

### Dataset Schema (300 Rows, 5 States)

| Column | Type | Example / Range | Notes |
|-------|------|----------------|-------|
| `id` | int | 1…300 | Unique row id |
| `month` | YYYY-MM | `2025-03` | Months within last 12 months |
| `state` | str | Arizona / California / Nevada / Texas / Utah | One of the five selected states |
| `state_abbr` | str | AZ / CA / NV / TX / UT | Standard two-letter codes |
| `population_million` | float | AZ 7.0–7.6, CA 38–40, NV 3.0–3.5, TX 29–31, UT 3.2–3.6 | Keep per-state relatively stable |
| `data_centers` | int | 20–400 | Approximated footprint count per state |
| `avg_temp_celsius` | float | 5–35 | Seasonal variation (hotter in summer; higher for AZ/TX/NV) |
| `precipitation_mm` | float | 5–120 | Lower in desert regions/months |
| `drought_index` | float | 0.0–1.0 | Higher = more drought stress |
| `cooling_efficiency` | float | 0.50–0.90 | Higher = more efficient cooling systems (tends to decrease in hot, dry conditions) |
| `total_water_use_mld` | float | 5,000–40,000+ | Linked to population, cooling load & number of data centers |

#### Derived Columns (calculated inside the app, not required in the CSV)

| Column | Formula | Description |
|--------|---------|-------------|
| `water_per_center` | `total_water_use_mld / data_centers` | Shows operational water use per data center |
| `stress_score` | `(drought_index * cooling_efficiency) / ln(1 + precipitation_mm)` | A simplified heuristic to estimate water stress |
&nbsp;
&nbsp;
***

#### Prompt used in Gemini CLI to generate the csv:
&nbsp;
---
<img width="502" height="360" alt="image" src="https://github.com/user-attachments/assets/1434dcaa-7d67-49c7-8058-52c5bf3d3efe" />


&nbsp;
&nbsp;
Paste this into the Gemini CLI shell:
```bash
Generate a CSV file named water_5states_300rows.csv with exactly 300 rows for these states: Arizona, California, Nevada, Texas, Utah.
Columns: id (1..300), month (YYYY-MM; last 12 months only), state, state_abbr, population_million (per-state plausible values), data_centers (20..400), avg_temp_celsius (seasonal), precipitation_mm (seasonal), drought_index (0..1; higher=drier), cooling_efficiency (0.50..0.90; slightly lower in hotter months), total_water_use_mld (population component + data_centers * f(temp) + noise). Make values plausible and varied by state and season. Save the file to the current directory.```

