# Database Overview

```mermaid
erDiagram

RESTAURANT ||--o{ MENU : owns

MENU ||--o{ CATEGORY : contains

CATEGORY ||--o{ ITEM : contains

CUSTOMER ||--o{ ORDER : places

ORDER ||--o{ ORDER_ITEM : contains

ITEM ||--o{ ORDER_ITEM : references

ORDER ||--|| PAYMENT : generates

ORDER ||--|| KITCHEN_TICKET : creates

RESTAURANT ||--o{ INVENTORY : maintains

RESTAURANT ||--o{ SUBSCRIPTION : subscribes
```