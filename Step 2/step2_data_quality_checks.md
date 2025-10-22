## Step 2: Data Quality Checks  

### Objective  
Ensure the integrity and reliability of the datasets before conducting analysis.  

### Methodology  
- Conducted thorough checks for:  
  - Mixed data types (e.g., numeric fields stored as strings).  
  - Missing values and null values across key columns.  
  - Outliers that could distort results (e.g., extremely high delays or revenues).  
  - Duplicate rows within `flights`, `tickets`, and `airport_codes`.  

### Actions Taken  
1. **Duplicates**: Removed duplicate records across flights and tickets datasets.  
2. **Mixed Data Types**: Standardized columns (airport codes → string, numeric fields → int/float).  
3. **Missing Values**: Handled nulls through imputation or exclusion depending on impact.  
4. **Outliers**: Reviewed extreme values and either capped, documented, or removed them.  

These checks ensured that only consistent and reliable data was used for further analysis.  
