Exported:
make_codebook_vignette(dbcode)
    calls exported functions:
        agree_and_scrape(dbname, dbcode, submit)
    calls internal functions:
        process_item(thisrow)
        unpack(item)
    data needed:
        dbnamelookup

Not exported:
check_and_assign(field)

process_item(thisrow)
    data needed:
        label_list

unpack(item)
    calls internal functions:
        check_and_assign(field)
           
