# Nine zones, annual area reserves, battery variable O&M 0.15 $/MWh on charge and discharge

Same as case E (`../0_nine_zones_w_multistage/results_ddp_annual_reserves`), except that every
storage resource has `Var_OM_Cost_per_MWh = 0.15` and `Var_OM_Cost_per_MWh_In = 0.15` (EPRI's data
leaves battery variable cost blank, so both are 0 in E).

How the inputs were made, from `example_systems/`:

```bash
SRC=0_nine_zones_w_multistage/inputs
NEW=0_nine_zones_w_multistage_annual_stor_vom/inputs
DATA="$SRC/WECC-9n test system/data"
# inputs_p1-5 copied from $SRC first (TDR_results, the 13 sampled weeks, included)
python3 $SRC/system_input_conversion.py   --inputs-root $NEW --source "$DATA"
python3 $SRC/resource_input_conversion.py --inputs-root $NEW --source "$DATA" --annual-crm --hydro-as-vre
# then Var_OM_Cost_per_MWh and Var_OM_Cost_per_MWh_In set to 0.15 in inputs_p*/resources/Storage.csv
```

Settings changed from the base case:

- `genx_settings.yml`: `CapacityReserveMargin: 2` (annual planning reserve margin).
- `multi_stage_settings.yml`: `WACC` renamed to `DiscountRate` (0.07, unchanged value).

Check against E before the cost change: every area's reserve requirement in all five periods,
and every capacity credit E reports, match these inputs.

Run with `julia --project=<GenX repo> Run.jl` from this folder; results go to `results/`.
