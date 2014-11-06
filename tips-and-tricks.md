scratchpad for useful tricks

### debug variables in Makefiles

    $(info VAR = ${VAR})

(must not be indented)

fancy version:

    debug = $(info $1 = $(value $1))  $(call debug VAR)

