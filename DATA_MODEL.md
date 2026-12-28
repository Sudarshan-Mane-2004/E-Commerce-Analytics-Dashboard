# Data model

Star schema with two small snowflakes (product and geography). Filters flow one way, from dimension to fact. Facts are not related to each other.

FactSales holds completed order lines and drives revenue. FactOrders is one row per order, for cancellations and shipping. FactOrderItems is every ordered line, including cancelled ones. Never add the three together.

DimCampaign[ChannelKey] is deliberately not related, to avoid two filter paths; Marketing Spend uses TREATAS.

```mermaid
erDiagram
    DimDate ||--o{ FactSales : "Date"
    DimCustomer ||--o{ FactSales : "CustomerKey"
    DimProduct ||--o{ FactSales : "ProductKey"
    DimGeography ||--o{ FactSales : "GeographyKey"
    DimPayment ||--o{ FactSales : "PaymentKey"
    DimShipping ||--o{ FactSales : "ShippingKey"
    DimMarketingChannel ||--o{ FactSales : "ChannelKey"
    DimCampaign ||--o{ FactSales : "CampaignKey"
    DimDate ||--o{ FactOrders : "Date"
    DimCustomer ||--o{ FactOrders : "CustomerKey"
    DimGeography ||--o{ FactOrders : "GeographyKey"
    DimPayment ||--o{ FactOrders : "PaymentKey"
    DimShipping ||--o{ FactOrders : "ShippingKey"
    DimMarketingChannel ||--o{ FactOrders : "ChannelKey"
    DimCampaign ||--o{ FactOrders : "CampaignKey"
    DimDate ||--o{ FactOrderItems : "Date"
    DimCustomer ||--o{ FactOrderItems : "CustomerKey"
    DimProduct ||--o{ FactOrderItems : "ProductKey"
    DimGeography ||--o{ FactOrderItems : "GeographyKey"
    DimPayment ||--o{ FactOrderItems : "PaymentKey"
    DimShipping ||--o{ FactOrderItems : "ShippingKey"
    DimMarketingChannel ||--o{ FactOrderItems : "ChannelKey"
    DimCampaign ||--o{ FactOrderItems : "CampaignKey"
    DimDate ||--o{ FactWebsiteSessions : "Date"
    DimCustomer ||--o{ FactWebsiteSessions : "CustomerKey"
    DimGeography ||--o{ FactWebsiteSessions : "GeographyKey"
    DimMarketingChannel ||--o{ FactWebsiteSessions : "ChannelKey"
    DimCampaign ||--o{ FactWebsiteSessions : "CampaignKey"
    DimDate ||--o{ FactCustomerActivity : "Date"
    DimCustomer ||--o{ FactCustomerActivity : "CustomerKey"
    DimSubCategory ||--o{ DimProduct : "SubCategoryKey"
    DimCategory ||--o{ DimSubCategory : "CategoryKey"
    DimRegion ||--o{ DimGeography : "RegionKey"
    DimDate ||--o{ FactOrders : "ShipDate (inactive)"
    DimDate ||--o{ DimCustomer : "SignupDate (inactive)"
```

| From (many) | To (one) | Active |
|---|---|---|
| FactSales[Date] | DimDate[Date] | Yes |
| FactSales[CustomerKey] | DimCustomer[CustomerKey] | Yes |
| FactSales[ProductKey] | DimProduct[ProductKey] | Yes |
| FactSales[GeographyKey] | DimGeography[GeographyKey] | Yes |
| FactSales[PaymentKey] | DimPayment[PaymentKey] | Yes |
| FactSales[ShippingKey] | DimShipping[ShippingKey] | Yes |
| FactSales[ChannelKey] | DimMarketingChannel[ChannelKey] | Yes |
| FactSales[CampaignKey] | DimCampaign[CampaignKey] | Yes |
| FactOrders[Date] | DimDate[Date] | Yes |
| FactOrders[CustomerKey] | DimCustomer[CustomerKey] | Yes |
| FactOrders[GeographyKey] | DimGeography[GeographyKey] | Yes |
| FactOrders[PaymentKey] | DimPayment[PaymentKey] | Yes |
| FactOrders[ShippingKey] | DimShipping[ShippingKey] | Yes |
| FactOrders[ChannelKey] | DimMarketingChannel[ChannelKey] | Yes |
| FactOrders[CampaignKey] | DimCampaign[CampaignKey] | Yes |
| FactOrderItems[Date] | DimDate[Date] | Yes |
| FactOrderItems[CustomerKey] | DimCustomer[CustomerKey] | Yes |
| FactOrderItems[ProductKey] | DimProduct[ProductKey] | Yes |
| FactOrderItems[GeographyKey] | DimGeography[GeographyKey] | Yes |
| FactOrderItems[PaymentKey] | DimPayment[PaymentKey] | Yes |
| FactOrderItems[ShippingKey] | DimShipping[ShippingKey] | Yes |
| FactOrderItems[ChannelKey] | DimMarketingChannel[ChannelKey] | Yes |
| FactOrderItems[CampaignKey] | DimCampaign[CampaignKey] | Yes |
| FactWebsiteSessions[Date] | DimDate[Date] | Yes |
| FactWebsiteSessions[CustomerKey] | DimCustomer[CustomerKey] | Yes |
| FactWebsiteSessions[GeographyKey] | DimGeography[GeographyKey] | Yes |
| FactWebsiteSessions[ChannelKey] | DimMarketingChannel[ChannelKey] | Yes |
| FactWebsiteSessions[CampaignKey] | DimCampaign[CampaignKey] | Yes |
| FactCustomerActivity[Date] | DimDate[Date] | Yes |
| FactCustomerActivity[CustomerKey] | DimCustomer[CustomerKey] | Yes |
| DimProduct[SubCategoryKey] | DimSubCategory[SubCategoryKey] | Yes |
| DimSubCategory[CategoryKey] | DimCategory[CategoryKey] | Yes |
| DimGeography[RegionKey] | DimRegion[RegionKey] | Yes |
| FactOrders[ShipDate] | DimDate[Date] | No |
| DimCustomer[SignupDate] | DimDate[Date] | No |