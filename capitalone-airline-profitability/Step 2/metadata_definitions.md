# Step 2a: Metadata Definitions

## Constants (Business Assumptions)

  ---------------------------------------------------------------------------------------
  Field                   Definition                      Value / Notes
  ----------------------- ------------------------------- -------------------------------
  SEATS_PER_FLIGHT        Maximum seat capacity per       200 seats
                          aircraft                        

  COST_PER_MILE           Operating cost per mile (Fuel,  \$9.18 per mile
                          Oil, Maintenance, Crew +        
                          Depreciation/Insurance/Other)   

  LANDING_FEE_MED         Airport landing/operational fee \$5,000 per landing
                          (Medium airport)                

  LANDING_FEE_LRG         Airport landing/operational fee \$10,000 per landing
                          (Large airport)                 

  DELAY_COST_PER_MIN      Cost incurred for each minute   \$75 per minute
                          of delay beyond free allowance  

  DELAY_FREE_MIN          Grace period for delays         15 minutes
                          (departure + arrival            
                          separately)                     

  AIRPLANE_UPFRONT_COST   Purchase cost per airplane      \$90,000,000

  BAGGAGE_FEE             Checked baggage fee             \$35 per bag

  BAGGAGE_RATE            Assumption of baggage per       50% passengers check 1 bag (per
                          passenger                       flight leg)
  ---------------------------------------------------------------------------------------

------------------------------------------------------------------------

## Derived Fields (Created During Analysis)

  -----------------------------------------------------------------------
  Field                      Definition
  -------------------------- --------------------------------------------
  ROUND_TRIP_ROUTE           Unique key combining origin and destination
                             (unordered, e.g., JFK---ORD)

  ROUND_TRIP_FLIGHTS_QTR     Number of round-trip flights in Q1
                             (excluding canceled flights)

  REVENUE_TOTAL              Ticket revenue + baggage revenue across all
                             flights in the route

  COST_TOTAL                 Operating costs (per mile × distance ×
                             flights + landing fees + delay costs)

  PROFIT_TOTAL               Revenue − Cost for the round-trip route

  COMPOSITE                  Weighted ranking score based on Profit,
                             Flights (Busy), and Delays (Punctuality)

  MARGIN_PCT                 Profit margin percentage = (Profit ÷
                             Revenue) × 100

  PROFIT_PER_RT              Average profit per round trip = Profit ÷
                             Round trip flights

  BREAKEVEN_RT_FLIGHTS       Required number of round trip flights to
                             recover upfront airplane cost

  MONTHS_TO_BREAKEVEN        Time to breakeven in months = (Breakeven RT
                             Flights ÷ Quarterly Flights) × 3
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Data Quality Notes

-   Removed duplicates and irrelevant columns.\
-   Filtered only medium and large U.S. airports.\
-   Excluded canceled flights from all calculations.\
-   Converted mixed data types (e.g., numeric delays, costs).\
-   Handled missing/null values with context-appropriate imputation or
    dropping.
