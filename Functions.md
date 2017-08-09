![main flows of data](https://github.com/socdataR/wonderapi/blob/master/data-raw/main%20flows%20of%20data.png)

### Exported:
**`getData(agree, db, querylist, add)`**
* calls : `combine_lists(list1, list2)`, `label_to_code(list_with_labels, dbcode)`, `make_query_table(query_result)`, (`wondr::make_query(wobj, database_id)`)
* data needed: `dbnamelookup`

**`show_databases`**
* data needed: `dbnamelookup`

### Not exported:
**`agree_and_scrape(dbname, dbcode, submit)`**

**`check_and_assign(field)`**

**`combine_lists(list1, list2)`**

**`conditional_as.numeric(.x)`**

**`getrows(thisrow, numcol)`**

**`label_to_code(list_with_labels, dbcode)`**
* data needed: `label_list`

**`make_codebook_vignette(dbcode)`**
* calls: `agree_and_scrape(dbname, dbcode, submit)`, `process_item(thisrow)`, `unpack(item)`
* data needed: `dbnamelookup`, `query_defaults`

**`make_label_lookup(db)`**
* calls: `agree_and_scrape(dbname, dbcode, submit)`
* data needed: `dbnamelookup`

**`make_param_list()`**

**`make_query_list(filename)`**
* calls: `make_param_list(param_node)`

**`make_query_table(query_result)`**
* calls: `getrows(thisrow, numcol)`, `conditional_as.numeric(.x)`, `replaceNAs(x)`

**`process_item(thisrow)`**
* data needed: `label_list`

**`replaceNAs(x)`**

**`unpack(item)`**
* calls internal function: `check_and_assign(field)`
           
