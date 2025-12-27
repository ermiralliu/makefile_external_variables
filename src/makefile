#include the file which defines the variable and define it if undefined, for problem solving:
-include version.mk
VERSION ?= unknown

SRC_VER := ../version

.PHONY: all

#added version.mk, so it's regeneration reruns each time.
all: version.mk
	@echo $(VERSION)

version.mk: $(SRC_VER)
	@echo "VERSION := $$(cat $<)" > $@
	
	
