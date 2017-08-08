### Exported:
**`getData(agree, db, querylist, add)`**
* calls exported functions: `make_query_table(query_result)`, (`wondr::make_query(wobj, database_id)`)
* calls internal functions: `combine_lists(list1, list2)`, `label_to_code(list_with_labels, dbcode)`
* data needed: `dbnamelookup`

**`make_codebook_vignette(dbcode)`**
* calls exported function: `agree_and_scrape(dbname, dbcode, submit)`
* calls internal functions: `process_item(thisrow)`, `unpack(item)`
* data needed: `dbnamelookup`, `query_defaults`

**`make_label_lookup(db)`**
* calls internal function: `agree_and_scrape(dbname, dbcode, submit)`
* data needed: `dbnamelookup`

**`make_query_list(filename)`**
* calls internal function: `make_param_list(param_node)`

**`make_query_table(query_result)`**
* calls internal functions: `getrows(thisrow, numcol)`, `conditional_as.numeric(.x)`, `replaceNAs(x)`

### Not exported:
**`check_and_assign(field)`**

**`conditional_as.numeric(.x)`**

**`getrows(thisrow, numcol)`**

**`process_item(thisrow)`**
* data needed: `label_list`

**`replaceNAs(x)`**

**`unpack(item)`**
* calls internal function: `check_and_assign(field)`
           
