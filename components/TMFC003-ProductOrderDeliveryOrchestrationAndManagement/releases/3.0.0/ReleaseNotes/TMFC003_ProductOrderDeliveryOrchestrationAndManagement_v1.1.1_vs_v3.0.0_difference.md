# TMFC003 – Product Order Delivery Orchestration and Management

Copyright © TM Forum 2026. All Rights Reserved.

This document and translations of it may be copied and furnished to others, and derivative works that comment on or otherwise explain it or assist in its implementation may be prepared, copied, published, and distributed, in whole or in part, without restriction of any kind, provided that the above copyright notice and this section are included on all such copies and derivative works. However, this document itself may not be modified in any way, including by removing the copyright notice or references to TM FORUM, except as needed for the purpose of developing any document or deliverable produced by a TM FORUM Collaboration Project Team (in which case the rules applicable to copyrights, as set forth in the [TM FORUM IPR Policy](http://www.tmforum.org/IPRPolicy/11525/home.html), must be followed) or as required to translate it into languages other than English.

The limited permissions granted above are perpetual and will not be revoked by TM FORUM or its successors or assigns.

This document and the information contained herein is provided on an “AS IS” basis and TM FORUM DISCLAIMS ALL WARRANTIES, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTY THAT THE USE OF THE INFORMATION HEREIN WILL NOT INFRINGE ANY OWNERSHIP RIGHTS OR ANY IMPLIED WARRANTIES OF MERCHANTABILITY OR FITNESS FOR A PARTICULAR PURPOSE.

Direct inquiries to the TM Forum office:

100 Enterprise Drive<br>Suite 301 #1649<br>Rockaway, NJ 07866, USA<br>Tel No. +1 862 227 1648<br>TM Forum Web Page: [www.tmforum.org](http://www.tmforum.org/)

## Specification differences: v2.0.0 → v3.0.0

| | Old | New |
|---|---|---|
| Version | 2.0.0 | 3.0.0 |
| Source file | `TMFC003_Product_Order_Delivery_Orchestration_and_Management_v2.0.0.pdf` | `TMFC003_Product_Order_Delivery_Orchestration_and_Management.md` |
| Pages | 27 |  |
| Release Status | Pre-production | — |
| Maturity Level | General Availability (GA) | — |
| Approval Status | TM Forum Approved | — |
| Team Approved Date | 11-Mar-2025 | — |

## Summary of changes

| Section | Added | Removed | Changed |
|---|---|---|---|
| eTOM | 0 | 14 | 3 |
| SID | 5 | 0 | 0 |
| FF | 22 | 4 | 10 |
| Exposed APIs | 1 | 1 | 1 |
| Dependent APIs | 12 | 1 | 11 |
| Events | 96 | 0 | 0 |

## 1. Overview

*No change.*

*Not compared (Description, ODA Function Block): the value could not be read from one of the two documents.*

## 2.1 eTOM business activities

**Added (0)**
*(none)*

**Removed (14)**
| Key | Detail |
|---|---|
| 1.3.3.12 Manage Customer Order Fulfillment | Manage Customer Order Fulfillment |
| 1.3.3.9 Customer Order Orchestration | Customer Order Orchestration |
| 1.3.3.13 Manage Customer Order Delivery | Manage Customer Order Delivery |
| 1.2.9 Product Offering Purchasing | Product Offering Purchasing |
| 1.2.9.5 Complete Product Offering Purchase | Complete Product Offering Purchase |
| 1.2.27.2 Manage Product Order Fulfillment | Manage Product Order Fulfillment |
| 1.2.27.3 Manage Product Order Delivery | Manage Product Order Delivery |
| 1.4.5.6.1 Assess Service Request | Assess Service Request |
| 1.5.6 Resource Provisioning | Resource Provisioning |
| 1.5.6.7 Issue Resource Order | Issue Resource Order |
| 1.5.5 Resource Order Management | Resource Order Management |
| 1.5.5.6 Manage Resource Order Capture | Manage Resource Order Capture |
| 1.5.5.6.1 Initiate Resource Order Capture | Initiate Resource Order Capture |
| 1.6.8.5 Issue Business Partner Order | Issue Business Partner Order |

**Changed (3)**
| Key | Field | Old | New |
|---|---|---|---|
| 1.3.3 Customer Order Processing Management | name | Customer Order Handling Customer Order Processing Management | Customer Order Processing Management |
| 1.3.3 Customer Order Processing Management | description | Customer Order Handling processes are responsible for accepting and issuing orders. They deal with pre-order feasibility determination, credit authorization, o… | Customer Order Processing Management business process directs and controls all activities that operationally realize orders for customer. |
| 1.4.5 Service Activation Management | name | Service Configuration & Activation | Service Activation Management |
| 1.4.5.6 Issue Service Orders | name | Issue Service Order | Issue Service Orders |
| 1.4.5.6 Issue Service Orders | description | Issue correct and complete service orders. | Issue correct and complete service orders |

## 2.2 SID ABEs

**Added (5)**
| SID ABE Level 1 | SID ABE Level 2 |
|---|---|
| Product Order ABE |  |
| Business Partner Product Order ABE |  |
| Customer Product Order ABE | CustomerProductOfferingOrderItem BE |
| Customer Product Order ABE | CustomerProductOrder BE |
| Customer Product Order ABE | CustomerProductOrderItem BE |

**Removed (0)**
*(none)*

*The old document listed no SID ABEs — its 2.2 table states "none", so every entry above is new.*

## 2.4 Functional Framework Functions

**Added (22)**
| Key | Detail |
|---|---|
| 120 Customer Order Capturing | Customer Order Capturing |
| 172 Customer Order Reporting | Customer Order Reporting |
| 177 Customer Order Take-over Management | Customer Order Take-over Management |
| 178 Customer Order Administration | Customer Order Administration |
| 181 Product Order Data Collection | Product Order Data Collection |
| 204 Customer Order Entry Finalization | Customer Order Entry Finalization |
| 205 Customer Order Eligibility Validation | Customer Order Eligibility Validation |
| 208 Customer Order Change Management | Customer Order Change Management |
| 209 Customer Order Cancellation | Customer Order Cancellation |
| 211 Customer Order Activity Supervision | Customer Order Activity Supervision |
| 212 Customer Order Versioning | Customer Order Versioning |
| 213 Pending Customer Orders Maintenance | Pending Customer Orders Maintenance |
| 366 Customer Order Management | Customer Order Management |
| 647 Partner Order Management | Partner Order Management |
| 716 Order Data Enrichment | Order Data Enrichment |
| 717 Calculated Order Data Enrichment | Calculated Order Data Enrichment |
| 718 Customer Order Validation | Customer Order Validation |
| 719 Customer Order Storage | Customer Order Storage |
| 1123 Customer Order Initialization | Customer Order Initialization |
| 1172 Business Partner Order Storage Management | Business Partner Order Storage Management |
| 1173 Business Partner Order Lifecycle Management | Business Partner Order Lifecycle Management |
| 1325 Customer Order Distribution | Customer Order Distribution |

**Removed (4)**
| Key | Detail |
|---|---|
| 723 Customer Order Item Decomposition | Customer Order Item Decomposition |
| 342 Mass Service/product pre-activation | Mass Service/product pre-activation |
| 743 Number Portability Orchestration | Number Portability Orchestration |
| 724 Customer Order Work Item Decomposition | Customer Order Work Item Decomposition |

**Changed (10)**
| Key | Field | Old | New |
|---|---|---|---|
| 16 Fallout Automated Correction | description | Fallout Automated Correction function tries to automatically fix fallouts in workflows before they go to a human for handling. This includes a Fallout Rules En… | Fallout Automated Correction function tries to automatically fix fallouts in workflows before they go to a human for handling. This includes a Fallout Rules En… |
| 18 Fallout Management to Fulfillment Application Accessing | description | Fallout Management to Fulfillment Application Accessing function provides a variety of tools to facilitate Fallout Management access to other applications and … | Fallout Management to Fulfillment Application Accessing function provides a variety of tools to facilitate Fallout Management access to other applications and … |
| 23 Fallout Dashboard System Log-in Accessing | description | Fallout Dashboard System Log-in Accessing provides auto logon capability into various applications needed to analyze and fix fallout | Fallout Dashboard System Log-in Accessing provides auto logon capability into various applications needed to analyze and fix fallout. |
| 174 Ordering Customer Order Error Resolution | name | Customer Order Error Resolution Support | Ordering Customer Order Error Resolution |
| 174 Ordering Customer Order Error Resolution | description | Customer Order Error Resolution Support provides to view pool of orders resulted in error or stuck orders and enable the Customer Support to act accordingly (e… | Ordering Customer Order Error Resolution provides to view pool of orders resulted in error or stuck orders during ordering and enable the Customer Support to a… |
| 175 Customer Support Jeopardy Notification | description | Customer Support Jeopardy Notification provide to view jeopardy notifications queue and enable the Customer Support to act accordingly (e.g., notify customer o… | Customer Support Jeopardy Notification provide to view jeopardy notifications queue and enable the Customer Support to act accordingly (e.g. notify customer on… |
| 214 Customer Order Orchestration | description | The Customer Order Orchestration function provides workflow and orchestration capabilities at the Product Order Item level for a dedicated Customer Order. Cust… | The Customer Order Orchestration function provides workflow and orchestration capabilities at the Product Order Item level for a dedicated Customer Order. Cust… |
| 215 Retro-active Order Orchestration | name | Retro-active order orchestration | Retro-active Order Orchestration |
| 215 Retro-active Order Orchestration | description | Retro-active Order Orchestration provides submission of a retroactive order with a past effective date (e.g., retroactive price plan change) and the handling o… | Retro-active Order Orchestration provides submission of a retro-active order with a past effective date (e.g. retroactive price plan change) and the handling o… |
| 756 Fallout Rule Based Error Correction | description | Fallout Rule Based Error Correction function provides the capability to handle various errors or error types based on pre-defined rules. These rules can facili… | Fallout Rule Based Error Correction function provides the capability to handle various errors or error types based on pre-defined rules. These rules can facili… |
| 1202 Delivery Items Identification | description | The Delivery Items Identification function allows in the context of a customer order to consult catalogs and installed bases to identify what needs to be deliv… | The Delivery Items Identification function allows in the context of a customer order to consult catalogues and installed bases to identify what needs to be del… |
| 1203 Order Preparation | description | The Order Preparation Function allows in the context of a customer order to prepare a Service Order, Supplier Order, Stock Item Order or Work Order with the ne… | The Order Preparation Function allows in the context of a customer order to prepare a Service Order, Supplier Order, Stock Item Order or Work Order with the ne… |

## 3 Exposed APIs

**APIs added (1)**
| API | Name | Mandatory / Optional | Version(s) |
|---|---|---|---|
| TMF622 | Product Ordering Management API | Mandatory | 4, 5 |

**APIs removed (1)**
| API | Name | Mandatory / Optional |
|---|---|---|
| TMF688 |  | Optional |

**Changed on retained APIs (1)**
| API | Field | Old | New |
|---|---|---|---|
| TMF701 | Version(s) | 4 | 4, 5 |

*1 API(s) present in both versions. The old document has no Version column, so its APIs are taken to be version 4 (1 of 1).*

## 3 Dependent APIs

**APIs added (12)**
| API | Name | Mandatory / Optional | Version(s) |
|---|---|---|---|
| TMF632 | Party Management API | Optional | 4, 5 |
| TMF646 | Appointment Management API | Optional | 4 |
| TMF648 | Quote Management API | Optional | 4, 5 |
| TMF651 | Agreement Management API | Optional | 4 |
| TMF666 | Account Management API | Optional | 4, 5 |
| TMF669 | Party Role Management API | Optional | 4, 5 |
| TMF673 | Geographic Address Management API | Optional | 4, 5 |
| TMF674 | Geographic Site Management API | Optional | 4, 5 |
| TMF675 | Geographic Location Management API | Optional | 4 |
| TMF676 | Payment Management API | Optional | 4 |
| TMF679 | Product Offering Qualification Management API | Optional | 4, 5 |
| TMF921 | Intent Management API | Optional | 5 |

**APIs removed (1)**
| API | Name | Mandatory / Optional |
|---|---|---|
| TMF688 |  | Optional |

**Changed on retained APIs (11)**
| API | Field | Old | New |
|---|---|---|---|
| TMF620 | Version(s) | 4 | 4, 5 |
| TMF622 | Mandatory / Optional | Mandatory | Optional |
| TMF622 | Version(s) | 4 | 4, 5 |
| TMF634 | Version(s) | 4 | 4, 5 |
| TMF637 | Version(s) | 4 | 4, 5 |
| TMF638 | Version(s) | 4 | 4, 5 |
| TMF641 | Mandatory / Optional | Mandatory | Optional |
| TMF641 | Version(s) | 4 | 4, 5 |
| TMF652 | Name | Resource Ordering Management API | Resource Order Management API |
| TMF652 | Version(s) | 4 | 4, 5 |
| TMF701 | Version(s) | 4 | 4, 5 |

*9 API(s) present in both versions. The old document has no Version column, so its APIs are taken to be version 4 (9 of 9). TMF639 appear in both documents' section text but a table row could only be parsed in one, so they are reported as neither added nor removed.*

## 3 Events

**Added (96)** — 34 published across 2 API(s), 62 subscribed across 20 API(s)

**Published**
| API | Name | Version(s) | Events |
|---|---|---|---|
| TMF622 | Product Ordering Management API |  | productOrderStateChangeEvent, productOrderCreateEvent, productOrderAttributeValueChangeEvent, productOrderDeleteEvent, productOrderInformationRequiredEvent, cancelProductOrderCreateEvent, cancelProductOrderStateChangeEvent, cancelProductOrderInformationRequiredEvent |
| TMF701 | Process Flow Management API |  | processFlowCreateEvent, processFlowStateChangeEvent, processFlowDeleteEvent, processFlowAttributeValueChangeEvent, taskFlowCreateEvent, taskFlowStateChangeEvent, taskFlowDeleteEvent, taskFlowAttributeValueChangeEvent, taskFlowInformationRequiredEvent, processCreateEvent, processStateChangeEvent, pr… |

**Subscribed**
| API | Name | Version(s) | Events |
|---|---|---|---|
| TMF641 | Service Ordering Management API |  | serviceOrderAttributeValueChangeEvent, serviceOrderInformationRequiredEvent, serviceOrderMilestoneEvent, serviceOrderJeopardyEvent, serviceOrderDeleteEvent, cancelServiceOrderStateChangeEvent, cancelServiceOrderInformationRequiredEvent, serviceOrderStateChangeEvent |
| TMF652 | Resource Order Management API |  | resourceOrderStateChange, resourceOrderAttributeValueChangeEvent, resourceOrderInformationRequiredEvent, cancelResourceOrderStateChange, cancelResourceOrderInformationRequiredEvent |
| TMF675 | Geographic Location Management API |  | geographicLocationCreateEvent, geographicLocationAttributeValueChangeEvent, geographicLocationDeleteEvent |
| TMF674 | Geographic Site Management API |  | geographicSiteCreateEvent, geographicSiteAttributeValueChangeEvent, geographicSiteDeleteEvent, geographicSiteStatusChangeEvent, geographicSiteStateChangeEvent |
| TMF673 | Geographic Address Management API |  | geographicAddressValidationStateChangeEvent, geographicAddressAttributeValueChangeEvent, geographicAddressCreateEvent, geographicAddressDeleteEvent |
| TMF921 | Intent Management API |  | intentCreateEvent, intentStatusChangeEvent, intentDeleteEvent, intentAttributeValueChangeEvent |
| TMF646 | Appointment Management API |  | appointmentStateChange, appointmentCreateEvent, appointmentAttributeValueChangeEvent, appointmentDeleteEvent |
| TMF679 | Product Offering Qualification Management API |  | productOfferingQualificationCreateEvent, productOfferingQualificationAttributeValueChangeEvent, productOfferingQualificationStateChangeEvent, productOfferingQualificationDeleteEvent, productOfferingQualificationInformationRequiredEvent, checkProductOfferingQualificationCreateEvent, checkProductOffe… |
| TMF632 | Party Management API |  | individualDeleteEvent, organizationDeleteEvent |
| TMF669 | Party Role Management API |  | partyRoleDeleteEvent, partyRoleSpecificationDeleteEvent |
| TMF676 | Payment Management API |  | paymentDeleteEvent |
| TMF666 | Account Management API |  | billingAccountDeleteEvent |
| TMF651 | Agreement Management API |  | agreementDeleteEvent |
| TMF639 | Resource Inventory Management API |  | resourceDeleteEvent |
| TMF634 | Resource Catalog Management API |  | resourceSpecificationDeleteEvent |
| TMF638 | Service Inventory Management API |  | serviceDeleteEvent |
| TMF633 | Service Catalog Management API |  | serviceSpecificationDeleteEvent |
| TMF637 | Product Inventory Management API |  | productCreateEvent, productAttributeValueChangeEvent, productStateChangeEvent, productDeleteEvent, productBatchEvent |
| TMF620 | Product Catalog Management API |  | productSpecificationDeleteEvent, productOfferingDeleteEvent, productOfferingPriceDeleteEvent |
| TMF648 | Quote Management API |  | quoteDeleteEvent |

**Removed (0)**
*(none)*

*The old document presents its Events section as a diagram with no table, so these are additions relative to what that document tabulated. Unlike the SID section, its diagram may well have depicted events, so this is not evidence that none existed.*

## 5.1 TMF Standards related versions

| Standard | Old | New |
|---|---|---|
| Functional Framework | 23.5 | v26.0 |
| SID | 23.5 | v26.0 |
| eTOM | 23.5 | v26.0 |

## Extraction caveats

This comparison is derived from each side's own document (the persisted Markdown when one exists, otherwise the PDF) by structured extraction, so it is only as good as what could be read back out of it - a side read from Markdown carries none of the PDF-specific caveats below. Anything listed here limits how far the findings above should be trusted.

- **v2.0.0** (old): 2.2 SID ABEs table states "none"
- **v2.0.0** (old): exposed_apis: 3 of 3 rows had unreliable resource/operation text (mis-detected table column boundary)
- **v2.0.0** (old): dependent_apis: TMF639 appear in the section text but no table row could be parsed for them
- **v2.0.0** (old): dependent_apis: 12 of 13 rows had unreliable resource/operation text (mis-detected table column boundary)
- API comparison is at API level (identity, name, mandatory/optional, versions). Per-resource and per-operation rows are not diffed, because a mis-detected table column boundary in a PDF can interleave two cells' characters and silently corrupt resource names.
- Where a document states no API version (the older layout has no Version column), its APIs are taken to be version 4. That is a stated assumption, not something read from the page.
- A field is only reported as changed when both documents state a value for it. A blank on one side means that document did not record it, which is not evidence of a change.
