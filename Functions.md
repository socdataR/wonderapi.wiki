Exported:
1. 1. 1. 1. 1. make_codebook_vignette(dbcode)
1. 1. 1. 1. kjhgkjh
1. 1. 1. 1. 
*     calls exported functions:
*         1. agree_and_scrape(dbname, dbcode, submit)
*     calls internal functions:
*         process_item(thisrow)
*         unpack(item)
*     data needed:
*         dbnamelookup

Not exported:
check_and_assign(field)

process_item(thisrow)
    data needed:
        label_list

unpack(item)
    calls internal functions:
        check_and_assign(field)
           
