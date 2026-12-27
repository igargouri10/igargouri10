<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/signature-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/signature-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/signature-dark.svg">
  <img src="assets/signature-light.svg" width="100%" alt="Ismail Gargouri. Three bad characters in the name are caught and moved to quarantine: a duplicate, an invalid character and a wrong type.">
</picture>

# Bad data stops here.

I'm a **data engineer**. I build pipelines that test their data before anyone uses it, and the apps that run on them.<br>
Authorized to work in the U.S. Open to relocation.

<a href="https://ismail-gargouri.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-portfolio-dark.svg"><img src="assets/btn-portfolio-light.svg" height="36" alt="Portfolio"></picture></a>
<a href="https://www.linkedin.com/in/ismail-gargouri/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-linkedin-dark.svg"><img src="assets/btn-linkedin-light.svg" height="36" alt="LinkedIn"></picture></a>
<a href="https://arxiv.org/abs/2605.20500"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-paper-dark.svg"><img src="assets/btn-paper-light.svg" height="36" alt="Paper on arXiv"></picture></a>

## StatsBomb lakehouse

<a href="https://github.com/igargouri10/statsbomb-lakehouse"><picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/lakehouse-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/lakehouse-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/lakehouse-dark.svg">
  <img src="assets/lakehouse-light.svg" width="100%" alt="World Cup 2022 lakehouse: bronze, silver and gold tables, then a quality gate, feeding a Tableau dashboard with a map of all 1,453 shots.">
</picture></a>

A PySpark pipeline on Databricks for every match of the 2022 World Cup. The last task is a quality gate: it checks the goals in the event data against all 64 official scores. The gold tables feed a public Tableau dashboard.

[Code](https://github.com/igargouri10/statsbomb-lakehouse) · [Dashboard](https://public.tableau.com/app/profile/ismail.gargouri/viz/WorldCup2022ShotsandxGStatsBombLakehouse/WorldCup2022xG) · PySpark, Delta Lake, Unity Catalog, Tableau

## Also built

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/igargouri10/football-analytics-platform"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/elt-dark.svg">
  <img src="assets/elt-light.svg" width="100%" alt="16 injected faults: baseline tests caught 7, expanded manual tests caught 16, manual plus LLM tests caught 16.">
</picture></a>

**ELT data-quality testing**<br>
Can an LLM write useful data tests? I injected 16 faults into a football pipeline and compared three test suites. Published at ICSEng 2026, with Hassan Reza.

[Code](https://github.com/igargouri10/football-analytics-platform) · [Paper](https://arxiv.org/abs/2605.20500)<br>
Airflow, dbt, DuckDB, Snowflake

</td>
<td width="50%" valign="top">
<a href="https://kitchen-guide.vercel.app"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/kitchen-guide-dark.svg">
  <img src="assets/kitchen-guide-light.svg" width="100%" alt="Kitchen Guide home page showing a Tunisian shakshuka recipe.">
</picture></a>

**Kitchen Guide**<br>
Plans a week of dinners and prices the shopping list at your own supermarket. A daily pipeline collects Kroger prices and quarantines the odd ones.

[Code](https://github.com/igargouri10/kitchen-guide) · [Live](https://kitchen-guide.vercel.app)<br>
Python, dbt, Postgres, Next.js

</td>
</tr>
</table>

**More projects**

- [Safe RL recommendations](https://github.com/igargouri10/healthy-lifestyle-rl): a simulated 60-day lifestyle planner where a safety layer clips unsafe advice. [Live](https://igargouri10.github.io/healthy-lifestyle-rl/)
- [Wardrobe Assistant](https://github.com/igargouri10/wardrobe-app): outfits from your own clothes, with photos that never leave your device. [Live](https://wardrobe-drawer-assistant.vercel.app)
- [Dam3a](https://github.com/igargouri10/dam3a): a football prediction game with leaderboards and fantasy squads. [Live](https://football-prediction-platform-live.vercel.app)
- [SkinShop](https://github.com/igargouri10/skinshop): a beauty store for Tunisia in French, Arabic and English.

**Tools:** Python, SQL, PySpark, dbt, Airflow, Databricks, Snowflake, Postgres, DuckDB, Tableau, TypeScript
