# NMD Business Development & Sales Pipeline Analytics – Synthetic Dataset

This dataset is synthetic and created for a Power BI portfolio project. It does not contain actual NMD Infotech customer or employee performance data.

## Files
- NMD_Business_Development_CRM_Dataset.xlsx: Multi-sheet workbook containing all tables.
- Individual CSV files: One file per table for Power BI import.
- Data_Dictionary.csv: Column definitions and key descriptions.
- Initial_Data_Profile.csv: Initial row/null/distinct-value profile.

## Tables
- Leads: 5,000
- Opportunities: 2,000
- Customers: 1,200
- Sales_Executives: 15
- Campaigns: 30
- Activities: 10,000
- Monthly_Targets: 360
- Services: 6

## Data period
- Business activity: 2025-01-01 to 2026-10-31
- Monthly target plan: 2025-01-01 to 2026-12-01

## Key business definitions
- LeadStatus = Converted means an opportunity was created from that lead; it does not mean the deal was won.
- OpportunityStatus = Won, Lost, or Open.
- Weighted pipeline should include Open opportunities only: DealAmountINR * Probability.
- Total Revenue should include Won opportunities only.
- CustomerID is populated for Won opportunities; open and lost opportunities have no acquired customer record.

## Relationship notes
- Leads[LeadID] -> Opportunities[LeadID] (one-to-many in the conceptual business model; generated data uses one opportunity per converted lead).
- Customers[CustomerID] -> Opportunities[CustomerID] (one-to-many in the conceptual business model; generated data currently maps one won opportunity per acquired customer).
- Sales_Executives[SalesRepID] -> Leads[SalesRepID], Opportunities[SalesRepID], Activities[SalesRepID], Monthly_Targets[SalesRepID].
- Campaigns[CampaignID] -> Leads[CampaignID] and Opportunities[CampaignID].
- Services[ServiceID] -> Leads[ServiceID] and Opportunities[ServiceID].
- Activities references Leads and may also reference Opportunities. We'll decide the appropriate reporting relationships during modelling rather than activating every possible path.

## Important
The data is intentionally realistic but synthetic. Validate keys, date logic, nulls and relationships before building measures.
