Exported:
1. make_codebook_vignette(dbcode)
1. 1. calls exported functions:
1. 1. 1. agree_and_scrape(dbname, dbcode, submit)
1. 1. calls internal functions:
1. 1. 1. process_item(thisrow)
1. 1. 1. unpack(item)
1. 1. data needed:
1. 1. 1. dbnamelookup

Not exported:
check_and_assign(field)

process_item(thisrow)
    data needed:
        label_list

unpack(item)
    calls internal functions:
        check_and_assign(field)
           
