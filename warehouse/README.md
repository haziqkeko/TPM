## Data Warehouse (Data Engineer)
Task: store the cleaned TPM datasets in a DuckDB warehouse and document the ERD and schema.

## ERD
![ERD](erd.png)

## Tables and grain
| Table | Grain (one row per...) |
|---|---|
| dim_vehicle | vehicle |
| fact_readout | vehicle per time step |
| vehicle_tte | train vehicle |
| vehicle_label | validation or test vehicle |
| dim_sensor | sensor column |
| data_dictionary | column per source file |
| cleaning_log | cleaning action |

## Files
- `build_warehouse.ipynb`: Colab notebook that builds the warehouse from the cleaned CSV files
- `schema.sql`: table definitions
- `erd.png`: entity-relationship diagram

## Where is the database?
The database file (`tpm.duckdb`, about 665 MB) is too large for GitHub. It is stored in the team Google Drive (TPM/warehouse). 
Anyone can rebuild it by running the notebook.

## Data notes
- 5 vehicles (2 train, 3 test) have no sensor readouts after cleaning.
- No missing values remain in the cleaned readouts.
