**Filter symbols in text**

`def filter_symb(compare):`
    `base_replace = "$#?/-.,:\|*+@!%^()=~"`
    `double_space = "  "`
    `for sym in base_replace:`
        `if sym in compare:`
            `compare = compare.replace(sym, " ")`
        `if double_space in compare:`
            `compare = compare.replace(double_space, " ")`
    `return compare`