Verboice implements the `Data Collector` of the Flow Results specification (see overview at https://github.com/FLOIP/flow-results, see role descriptions at https://github.com/FLOIP/flow-results/issues/6).

# Endpoints

## List flow results packages for a given call flow

`GET /api/projects/:project_id/call_flows/:call_flow_id/flow-results/packages`

## Get a package descripor

`GET /api/projects/:project_id/call_flows/:call_flow_id/flow-results/packages/:package_uuid`

## Get the data for a package

`GET /api/projects/:project_id/call_flows/:call_flow_id/flow-results/packages/:package_uuid/responses`







