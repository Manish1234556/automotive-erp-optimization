# Automotive ERP Process Flows

These diagrams describe conceptual ERP process flows for an automotive operating environment. They are designed for business analysis discussion and do not represent a live SAP system configuration.

## Procure-to-Pay

Procure-to-pay connects material requirements, purchasing, receiving, invoice verification, and supplier payment.

```mermaid
flowchart LR
A[Purchase Requisition] --> B[Purchase Order]
B --> C[Supplier Delivery]
C --> D[Goods Receipt]
D --> E[Invoice Verification]
E --> F[Vendor Payment]
F --> G[Financial Posting]
```

## Plan-to-Produce

Plan-to-produce converts demand and material availability into production execution and finished goods inventory.

```mermaid
flowchart LR
A[Demand Plan] --> B[MRP Run]
B --> C[Planned Order]
C --> D[Production Order]
D --> E[Material Staging]
E --> F[Production Confirmation]
F --> G[Finished Goods Receipt]
```

## Order-to-Cash

Order-to-cash connects customer demand, availability checks, delivery execution, billing, and cash collection.

```mermaid
flowchart LR
A[Customer Inquiry] --> B[Sales Order]
B --> C[Availability Check]
C --> D[Delivery]
D --> E[Goods Issue]
E --> F[Billing]
F --> G[Customer Payment]
```

## Inventory Replenishment

Inventory replenishment helps maintain material availability while controlling working capital.

```mermaid
flowchart LR
A[Stock Level Review] --> B[Reorder Point Trigger]
B --> C[Purchase Requisition or Planned Order]
C --> D[Procurement or Production]
D --> E[Goods Receipt]
E --> F[Updated Available Stock]
F --> A
```

## Maintenance-to-Repair

Maintenance-to-repair manages equipment issues from notification through repair completion and cost capture.

```mermaid
flowchart LR
A[Equipment Issue] --> B[Maintenance Notification]
B --> C[Maintenance Order]
C --> D[Parts and Labor Planning]
D --> E[Repair Execution]
E --> F[Technical Confirmation]
F --> G[Cost Settlement]
```

## Finance Integration Flow

Finance integration shows how operational events create accounting and controlling impact.

```mermaid
flowchart LR
A[Purchase Order] --> B[Goods Receipt]
B --> C[Inventory Accounting]
C --> D[Invoice Verification]
D --> E[Accounts Payable]
F[Production Confirmation] --> G[Cost Center and Product Costing]
H[Sales Billing] --> I[Accounts Receivable]
I --> J[Revenue and Margin Reporting]
E --> K[Financial Statements]
G --> K
J --> K
```
