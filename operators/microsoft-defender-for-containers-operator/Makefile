OPERATOR_NAME := $(notdir $(CURDIR))
TEMPLATE := basic.yaml
CATALOG_QUERY := .fbc.catalog_mapping[] | select(.template_name == "$(TEMPLATE)") | .catalog_names[]

.PHONY: catalogs validate-catalogs
catalogs:
	@set -eu; \
	versions=$$(yq -er '$(CATALOG_QUERY)' ci.yaml); \
	catalog=$$(opm alpha render-template basic -o yaml \
		--migrate-level bundle-object-to-csv-metadata catalog-templates/$(TEMPLATE)); \
	for version in $$versions; do \
		dir="../../catalogs/$$version/$(OPERATOR_NAME)"; \
		mkdir -p "$$dir"; \
		printf '%s\n' "$$catalog" > "$$dir/catalog.yaml"; \
	done

validate-catalogs:
	@set -eu; \
	versions=$$(yq -er '$(CATALOG_QUERY)' ci.yaml); \
	for version in $$versions; do \
		dir="../../catalogs/$$version/$(OPERATOR_NAME)"; \
		test -s "$$dir/catalog.yaml"; \
		opm validate "$$dir"; \
	done
