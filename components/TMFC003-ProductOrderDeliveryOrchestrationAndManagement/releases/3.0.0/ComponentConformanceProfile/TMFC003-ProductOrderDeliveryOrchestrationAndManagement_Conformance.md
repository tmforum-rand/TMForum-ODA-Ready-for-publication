# TMFC003 – ProductOrderDeliveryOrchestrationAndManagement – Conformance Profile – v3.0.0

Copyright © TM Forum 2026. All Rights Reserved.

This document and translations of it may be copied and furnished to others, and derivative works that comment on or otherwise explain it or assist in its implementation may be prepared, copied, published, and distributed, in whole or in part, without restriction of any kind, provided that the above copyright notice and this section are included on all such copies and derivative works. However, this document itself may not be modified in any way, including by removing the copyright notice or references to TM FORUM, except as needed for the purpose of developing any document or deliverable produced by a TM FORUM Collaboration Project Team (in which case the rules applicable to copyrights, as set forth in the [TM FORUM IPR Policy](http://www.tmforum.org/IPRPolicy/11525/home.html), must be followed) or as required to translate it into languages other than English.

The limited permissions granted above are perpetual and will not be revoked by TM FORUM or its successors or assigns.

This document and the information contained herein is provided on an “AS IS” basis and TM FORUM DISCLAIMS ALL WARRANTIES, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTY THAT THE USE OF THE INFORMATION HEREIN WILL NOT INFRINGE ANY OWNERSHIP RIGHTS OR ANY IMPLIED WARRANTIES OF MERCHANTABILITY OR FITNESS FOR A PARTICULAR PURPOSE.

Direct inquiries to the TM Forum office:

100 Enterprise Drive<br>Suite 301 #1649<br>Rockaway, NJ 07866, USA<br>Tel No. +1 862 227 1648<br>TM Forum Web Page: [www.tmforum.org](http://www.tmforum.org/)

## Component Overview

- **Component:** TMFC003 – ProductOrderDeliveryOrchestrationAndManagement
- **Version:** 3.0.0
- **Functional block:** CoreCommerce
- **Status:** roadmap
- **Publication date:** 2026-12-08
- **Conformance testing:** Possible. A CTK is published for each of TMFC003 – ProductOrderDeliveryOrchestrationAndManagement's 3 mandatory APIs: TMF622 (v5, v4), TMF620 (v5, v4) and TMF637 (v5, v4). The security requirement can be met with a static `canvasSystemRole`, which needs no CTK, or with TMF669 (v5, v4).

This component manages, orchestrates, and delivers Product Orders.

This profile lists what an implementation of TMFC003 must provide to pass conformance testing: the mandatory exposed and dependent APIs below, the security requirement (a static `canvasSystemRole`, TMF669, or TMF672 once implemented), the Canvas checks, and the CTK run configuration.

## Mandatory Exposed APIs (Require Conformance)

- **TMF622 – Product Ordering Management API**
    - At least one Version of this API must be present
    - API specification:
        - v5: https://tmf-open-api-table-documents.s3.eu-west-1.amazonaws.com/OpenApiTable/TMF622_Product_Ordering/5.0.0/swagger/TMF622-ProductOrdering-v5.0.0.oas.yaml
        - v4: https://tmf-open-api-table-documents.s3.eu-west-1.amazonaws.com/OpenApiTable/TMF622_Product_Ordering/4.0.0/swagger/TMF622_Product_Ordering_Management_API_v4.0.0_swagger.json
    - CTK:
        - v5: https://tmf-open-api-table-documents.s3.eu-west-1.amazonaws.com/OpenApiTable/TMF622_Product_Ordering/5.0.0/ctk/tmf622-v5.0.0-ctk-1.0.1.zip
        - v4: https://tmf-open-api-table-documents.s3.eu-west-1.amazonaws.com/OpenApiTable/TMF622_Product_Ordering/4.0.0/ctk/tmf622-v4.0.0-ctk-1.0.1.zip
    - Resources and operations (v5):
        - `productOrder`: GET, GET /id, POST, PATCH, DELETE
        - `cancelProductOrder`: GET, GET /id, POST
    - Resources and operations (v4):
        - `productOrder`: POST, GET, GET /id, PATCH, DELETE
        - `cancelProductOrder`: GET, GET /id, POST

*(Conformance MUST support one of the specified versions above.)*

## Mandatory Dependent APIs (Require Conformance)

- **TMF620 – Product Catalog Management API**
    - At least one Version of this API must be present
    - API specification:
        - v5: https://tmf-open-api-table-documents.s3.eu-west-1.amazonaws.com/OpenApiTable/TMF620_Product_Catalog/5.0.0/swagger/TMF620-Product_Catalog_Management-v5.0.0.oas.yaml
        - v4: https://tmf-open-api-table-documents.s3.eu-west-1.amazonaws.com/OpenApiTable/TMF620_Product_Catalog/4.1.0/swagger/TMF620_Product_Catalog_Management_API_v4.1.0_swagger.json
    - CTK:
        - v5: https://tmf-open-api-table-documents.s3.eu-west-1.amazonaws.com/OpenApiTable/TMF620_Product_Catalog/5.0.0/ctk/tmf620-v5.0.0-ctk-1.0.1.zip
        - v4: https://tmf-open-api-table-documents.s3.eu-west-1.amazonaws.com/OpenApiTable/TMF620_Product_Catalog/4.1.0/ctk/tmf620-v4.1.0-ctk-1.0.1.zip
    - Resources and operations (v5, v4):
        - `productSpecification`: GET, GET /id
        - `productOffering`: GET, GET /id
        - `productOfferingPrice`: GET, GET /id
- **TMF637 – Product Inventory Management API**
    - At least one Version of this API must be present
    - API specification:
        - v5: https://tmf-open-api-table-documents.s3.eu-west-1.amazonaws.com/OpenApiTable/TMF637_Product_Inventory/5.0.0/swagger/TMF637-ProductInventory-v5.0.0.oas.yaml
        - v4: https://tmf-open-api-table-documents.s3.eu-west-1.amazonaws.com/OpenApiTable/TMF637_Product_Inventory/4.0.0/swagger/TMF637_Product_Inventory_Management_API_v4.0.0_swagger.json
    - CTK:
        - v5: https://tmf-open-api-table-documents.s3.eu-west-1.amazonaws.com/OpenApiTable/TMF637_Product_Inventory/5.0.0/ctk/tmf637-v5.0.0-ctk-1.0.1.zip
        - v4: https://tmf-open-api-table-documents.s3.eu-west-1.amazonaws.com/OpenApiTable/TMF637_Product_Inventory/4.0.0/ctk/tmf637-v4.0.0-ctk-1.0.1.zip
    - Resources and operations (v5):
        - `product`: GET, GET /id, POST, PATCH, DELETE
    - Resources and operations (v4):
        - `product`: POST, GET, GET /id, PATCH, DELETE

*(Conformance MUST support one of the specified versions above.)*

## Security Conformance Requirements

The Component under test must comply with the Security Function requirements defined in the manifest. Specifically, the component must either expose and use the relevant Security APIs defined under the `securityFunction`, or provide a valid `canvasSystemRole`.

For **TMFC003 – ProductOrderDeliveryOrchestrationAndManagement**, the component must meet the security requirement in one of these ways, whatever the `required` flags in the manifest:

1. **Provide a valid static `canvasSystemRole`** on its own, with no security API, or
2. **Expose TMF669 (Party Role Management API)**, the canvas-identity API, or
3. **Expose TMF672 (User Role Permission Management API)**. *This option is not yet implemented in the Canvas or the conformance CTK, so it can't yet be used to pass conformance.*

### Option 1: Static canvasSystemRole
The component declares only a static `canvasSystemRole` under `securityFunction`, with no security API. The conformance CTK accepts this: the check that the security API returns at least one party role is skipped when only `canvasSystemRole` is used.

    securityFunction:
      canvasSystemRole: <role name>

### Option 2: Security API – TMF669
- **TMF669 – Party Role Management API**
    - API specification:
        - v5: https://tmf-open-api-table-documents.s3.eu-west-1.amazonaws.com/OpenApiTable/TMF669_Party_Role/5.0.0/swagger/TMF669-Party_Role_Management-v5.0.0.oas.yaml
        - v4: https://tmf-open-api-table-documents.s3.eu-west-1.amazonaws.com/OpenApiTable/TMF669_Party_Role/4.0.0/swagger/TMF669_Party_Role_Management_API_v4.0.0_swagger.json
    - CTK:
        - v5: https://tmf-open-api-table-documents.s3.eu-west-1.amazonaws.com/OpenApiTable/TMF669_Party_Role/5.0.0/ctk/tmf669-v5.0.0-ctk-1.0.1.zip
        - v4: https://tmf-open-api-table-documents.s3.eu-west-1.amazonaws.com/OpenApiTable/TMF669_Party_Role/4.0.0/ctk/tmf669-v4.0.0-ctk-1.0.1.zip

### Option 3: Security API – TMF672 (not yet implemented)
- **TMF672 – User Role Permission Management API**
    - API specification:
        - v5: https://tmf-open-api-table-documents.s3.eu-west-1.amazonaws.com/OpenApiTable/TMF672_User_Role_Permission/5.1.0/swagger/TMF672-User_Role_Permission_Management_API-v5.1.0.oas.yaml
        - v4: https://tmf-open-api-table-documents.s3.eu-west-1.amazonaws.com/OpenApiTable/TMF672_User_Role_Permission/4.0.0/swagger/TMF672_User_Role_Permission_Management_API_v4.0.0_swagger.json
    - CTK:
        - v5: https://tmf-open-api-table-documents.s3.eu-west-1.amazonaws.com/OpenApiTable/TMF672_User_Role_Permission/5.1.0/ctk/tmf672-v5.1.0-ctk-1.0.1.zip
        - v4: https://tmf-open-api-table-documents.s3.eu-west-1.amazonaws.com/OpenApiTable/TMF672_User_Role_Permission/4.0.0/ctk/tmf672-v4.0.0-ctk-1.0.1.zip

## Canvas Conformance

### Deployment Conformance
Canvas should be Kubernetes based and it is required to have the component deployment in a Kubernetes based environment. Cluster should be running on a supported Kubernetes version. Ensure that the Kubernetes manifests, deployment configurations, and custom resources are compatible with the targeted Kubernetes API version. Compatibility with 3 previous Kubernetes versions must also be considered for backward compatibility. Only trusted container images from reputable sources must be used.

The component deployment and the Kubernetes cluster must pass the following tests:

#### Step 0: Basic environment connectivity tests
- Kubectl configured correctly
- The configuration must be available and the context must be set to the correct cluster
- Kubectl should return pods in the `components` namespace (the `component_namespace` in the CTK's `CHANGE_ME.json`)

#### Step 1: Deployment component tests
- Component must be found in the established namespace
- Component must have deployed successfully (status: Complete)
- All exposed APIs must be accessible and return HTTP 200
- All exposed APIs must provide valid URLs
- Security API must return at least one party role with canvas system role defined, unless only `canvasSystemRole` is used
- CTKs for all exposed APIs must execute successfully without errors


### Configuration Conformance

- Helm chart MUST be used for deployment
- Configuration file MUST be in YAML
- Namespace MUST exist for Canvas and Components
- CRDs MUST exist for Components and API definitions
- Canvas operator and versioning webhook MUST be running

#### Step 0: Component file checks
- Helm manifest file must exist at the configured path
- File must contain valid YAML

#### Step 1: Component manifest checks
- Must contain a document of kind `Component`
- API version must be supported (`oda.tmforum.org/v1`)
- Must include `metadata` with name and labels
- Must include `spec`
- `coreFunction` must include exposed and dependent APIs
- Must include a `security` function
- Must include either `canvasSystemRole` or a partyRole API
- All resources must be labelled with the component name
- Component ID must match the standard specification
- All mandatory exposed and dependent APIs must match the standard specification versions
- All swagger URLs must be valid and accessible

## CTK Run Configuration

The CTK is configured with the `CHANGE_ME.json` in this component's CTK package in TMForum-ODA-Ready-for-publication: [`components/TMFC003-ProductOrderDeliveryOrchestrationAndManagement/releases/3.0.0/CTK/componentCTK/CHANGE_ME.json`](https://github.com/tmforum-rand/TMForum-ODA-Ready-for-publication/blob/main/components/TMFC003-ProductOrderDeliveryOrchestrationAndManagement/releases/3.0.0/CTK/componentCTK/CHANGE_ME.json). Set the values it marks as placeholders (such as the release name, component under test and product details) before running the CTK. A CTK package is published only for releases with status `preview` or `production`.
