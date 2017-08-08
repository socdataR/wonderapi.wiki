Exported:
1. make_codebook_vignette(dbcode)
* calls exported functions:
1. agree_and_scrape(dbname, dbcode, submit)
* calls internal functions:
1. process_item(thisrow)
1. unpack(item)
* data needed:
1. dbnamelookup

Not exported:
check_and_assign(field)

process_item(thisrow)
    data needed:
        label_list

unpack(item)
    calls internal functions:
        check_and_assign(field)
           
