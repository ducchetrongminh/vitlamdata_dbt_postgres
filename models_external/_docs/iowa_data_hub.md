{# One doc block per Iowa Data Hub column name. Every YAML references it with
   description: '{{ doc("<column_name>") }}'. Edit the text here, never in a YAML.
   A column that means something layer-specific (as loaded on a line, latest picked,
   current) says so in its model's description, not here. #}

{# ---- Keys ---- #}

{% docs order_line_key %}
A bigint hash of the whole raw row (generate_bigint_surrogate_key; README Q8): up to
2025-08-29 the row holds invoice_id, which ends in the line number; after, only the
whole row tells lines apart.
{% enddocs %}

{% docs product_key %}
Surrogate key of the product in `iowa_data_hub__dim_product`.
{% enddocs %}

{% docs store_key %}
Surrogate key of the store in `iowa_data_hub__dim_store`.
{% enddocs %}

{% docs vendor_key %}
Surrogate key of the vendor in `iowa_data_hub__dim_vendor`. On the fact: the item's
vendor at the time of the order, as on the line.
{% enddocs %}

{# ---- Order ---- #}

{% docs invoice_no %}
The order, a degenerate dimension (README Q8): invoice_id without its 5-digit line
number up to 2025-08-29, the whole id after, then the store and year, e.g.
INV-450000/2667/2022, so count(distinct invoice_no) counts orders. Invoice numbers
450000-454720 were issued twice in 2022, to other stores, so the number alone can name
two orders.
{% enddocs %}

{% docs invoice_type %}
'Return' when the id starts with RINV- (README Q8), else 'Order'. Returns carry negative
quantities (liquor_sales_2026 #7).
{% enddocs %}

{% docs order_date %}
ordered_on, the day the state billed the order, in Iowa. Why we don't follow
docs/dw-naming-conventions.md#46-date-and-time-suffixes (no suffix means Vietnam time):
the source has a date only, with no time to convert, and every Iowa date is local.
{% enddocs %}

{% docs order_year %}
The year of the source table the line comes from (liquor_sales_<year>). A constant in
each part of the union, so filtering on it reads only that year.
{% enddocs %}

{% docs category_ordered_on %}
Order date of the picked line. Chooses the category map's window: a code number can mean
another category before 2016-08-29. Not always the item's last order: the category
preference can pick an older line of the year.
{% enddocs %}

{% docs last_order_year %}
The latest year the row's store, vendor, category code or item ordered in. Its max is
the latest year read: the next run reads the year after it. Null on the unknown store
and vendor.
{% enddocs %}

{% docs bottle_qty %}
Bottles ordered (sales_bottles); a unit of a bulk item counts as one (liquor_sales_2016
#5). Negative on returns (liquor_sales_2026 #7).
{% enddocs %}

{% docs liter_qty %}
bottle_qty × the product's latest bottle_volume_ml / 1000 (README Q15), not the line's
sales_liters. NULL when the product has no volume.
{% enddocs %}

{% docs order_amt %}
sales_dollars, what the store pays the state, in USD. Not always bottles × retail: some
lines keep the previous month's price (README Q11). Whole dollars Nov 2025 - Jan 2026
(Q10).
{% enddocs %}

{% docs state_bottle_cost_unit_price %}
state_bottle_cost: what a bottle costs the state, in USD. On a sales line, NULL before
2025-07-01 (liquor_sales_2025 #3); on the catalog and the product dimension, the
current list.
{% enddocs %}

{% docs state_bottle_retail_unit_price %}
state_bottle_retail: the state's list price for a bottle, what a store pays, in USD. On
a sales line, NULL before 2025-07-01 (liquor_sales_2025 #3); on the catalog and the
product dimension, the current list.
{% enddocs %}

{% docs state_cost_amt %}
bottle_qty × state_bottle_cost_unit_price, what the bottles cost the state. NULL before
2025-07-01, with the cost (liquor_sales_2025 #3).
{% enddocs %}

{# ---- Product and category ---- #}

{% docs product_code %}
item_no, the item's number. Digits, kept as text; joins liquor_products.item_no (README
Q1). 'UNKNOWN' on the unknown product.
{% enddocs %}

{% docs product_name %}
im_desc, the item's description. Changes over time (liquor_sales_2026 #6). Keeps the
status codes it carries (DISCO, HA, USE CODE, ...). Which description (this line's,
catalog's, latest line's) is in the model's description.
{% enddocs %}

{% docs category_code %}
The item's category code, 7 digits. Codes retired in 2016, 2022 and 2024 are mapped to
their replacement by seed iowa_data_hub__legacy_category_map (README Q16, Q17, Q21).
'Unknown' when no source gives one. Whether it is as on a line or resolved is in the
model's description.
{% enddocs %}

{% docs category_name %}
The category's name (README Q21). A code's name can change (liquor_sales_2025 #5). Which
name (as loaded on a line, the code's latest, the catalog's) and its case are in the
model's description.
{% enddocs %}

{% docs historic_category_name %}
The category name on the item's latest line, type 3 (README Q21), e.g. an old-taxonomy
name such as 100 PROOF VODKA. For an item never sold, category_name.
{% enddocs %}

{% docs pack %}
Bottles per case. Changes over time for some items (#6). Which value (this line's,
catalog first) is in the model's description.
{% enddocs %}

{% docs inner_pack %}
As loaded; meaning unknown (README Q4).
{% enddocs %}

{% docs bottle_volume_ml %}
Volume of a bottle in ml. Flips between one bottle and the whole pack for some minis
(README Q15); 0 on 2 lines of 2015 (liquor_sales_2015 #3). Null for non-retail items
(ingredients, the magazine). Which value (this line's, catalog first) is in the model's
description.
{% enddocs %}

{% docs proof %}
The product's proof. Null where the catalog has 0.
{% enddocs %}

{% docs age_years %}
Age in years (README Q3). Null when no age is stated.
{% enddocs %}

{% docs upc %}
Not a key, shared across unrelated items (#9); do not join on it. 'Unknown' for the
all-zero placeholder.
{% enddocs %}

{% docs listed_date %}
list_on, when the item was listed. Can be after the snapshot date, in the future (listed
ahead of release) (#3).
{% enddocs %}

{# ---- Store ---- #}

{% docs store_code %}
store_no. 4 digits, or 6 starting 010; kept as text (#8).
{% enddocs %}

{% docs store_name %}
The store's name. Changes over time (#5); older names often lack the city suffix. Which
name (this line's, the latest) is in the model's description.
{% enddocs %}

{% docs store_city %}
City on the latest line. 'Unknown' when the latest line has no location (assumed cut out
of the source system), and for store 010206, which never has one.
{% enddocs %}

{% docs store_zip_code %}
5 digits. Fixes are in the model's description (store 2687's typo 57222, README Q12;
store 4307's 712-2, liquor_sales_2016 #3).
{% enddocs %}

{% docs county_fips_code %}
Iowa state code 19 + county code, 19001-19197.
{% enddocs %}

{% docs county_name %}
Upper case, e.g. POLK.
{% enddocs %}

{# ---- Vendor ---- #}

{% docs vendor_code %}
vendor_number, kept as text. 2 digits for a vendor under 100 before 2016-08-29 (10), 3
after (010) (liquor_sales_2016 #1). 'UNKNOWN' for the unknown vendor and on the few lines
without one (liquor_sales_2021 #1).
{% enddocs %}

{% docs vendor_name %}
The vendor's name. Changes over time (liquor_sales_2025 #6). Which name (this line's,
cleaned, today's) is in the model's description.
{% enddocs %}

{% docs historic_vendor_name %}
The latest name on this code's lines. For a code of the old system (10), the name it had
then.
{% enddocs %}
