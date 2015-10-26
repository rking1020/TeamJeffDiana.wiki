Welcome to the TeamJeffDiana wiki!


## Can TV and digital jointly increase sales?
Analyze QVC’s data to identify new markets that include campaigns, on-air personalities, on-air broadcast, and social networking.


* What are the products and product categories that sell best in the US market?
* How effective are QVC’s campaigns in driving product sales?
* How effective are QVC’s on-air broadcast and on-air personalities in driving product sales?
* What is the impact of QVC’s social networking presence on driving product sales?




###customer_master.csv
|Field | Definition |
|------|------------|
| CUSTOMER_ NBR | Identifier for a QVC customer |
| STATE | The state code of the customer address |
| ZIP_CODE | The zip code of the customer address |
| SHOPPER_SEGMENT_CODE | Code that represents a grouping/classification of a customer|
|EMAIL_HOLD_IND |Indicates that the customer has never been sent marketing emails |
|EMAIL_JANUARAY_ONLY_HOLD_IND |Indicates that the customer was withheld from emails in the month of January |
|NEW_CUSTOMER_IND | Indicates that the customer became a customer of QVC between 01-2015 and 03-2015 |

###order_master.csv
| Field    |    Definition                |
|---------|------------------------------|
| ORDER_NBR | Identifier for an order placed by a customer|
| ORDER_LINE_NBR | Line number for an order|
| CUSTOMER_NBR | Identifier for a QVC customer|
| PRODUCT_NBR | Identifier for a product sold by QVC|
| ORDER_PLATFORM | The platform in which the customer placed the order|
| ORDER_DATE | The date the order was placed|
| ORDER_TIME | The time the order was placed (24-HR)|
| TOTAL_LINE_AMT |  The total amount charged to the customer for the order line|

###product_master.csv
|Field | Definition |
|-------|-----------|
|PRODUCT_NBR | Identifier for a product sold by QVC |
|PRODUCT_DESCRIPTION | The description about the product sold by QVC |
|PRODUCT_CATEGORY | The merchandising category the product is assigned |
|BRAND_NAME | The Brand name of the product |