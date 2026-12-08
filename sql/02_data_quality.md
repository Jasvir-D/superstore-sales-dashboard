# Data quality summary
- 9,994 rows, 5,009 orders, 793 customers, 1,862 products (Jan 2015 - Dec 2018)
- 11 missing postal codes (all Burlington, Vermont), not used in the analysis
- No duplicate row IDs; 1 repeated line item in an order, kept
- No negative or zero sales or quantities
- 1,871 loss-making rows (about 19%), kept as real data and analysed in the dashboard
- No orders shipped before they were ordered