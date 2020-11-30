Testing
### Black Box Testing (10 marks)
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add Product | id = 111,<br/> Name = "Samsung Galaxy S10" | Product added |Product added  |Test successful "C:\Users\Kai\Desktop\Github\BlueJ-Part-A\app05-stock\Adding test"|
| 02 | Add Product | id = 112,<br/> Name = "Samsung Galaxy S20" | Product added |Product added |Test successful |
| 03 | Add Product | id = 113,<br/> Name = "Apple iPhone 11" | Product added |Product added |Test successful |
| 04 | Add Product | id = 114,<br/> Name = "Apple iPhone 12" | Product added |Product added  |Test successful|
| 05 | Add Product | id = 115,<br/> Name = "Motorola G9 Plus" | Product added |Product added |Test successful|
| 06 | Add Product<br/>(duplicate ID) | id = 103,<br/> name = "New Product" | Error Message |  |  |
| 07 | Add Product<br/>(blank name) | id = 116,<br/> name = "" | Error Message |  | |
| 08 | Remove Product | id = 113| Product removed | Product removed | Test successful "C:\Users\Kai\Desktop\Github\BlueJ-Part-A\app05-stock\Remove test"|
| 09 | Remove Product<br/>(invalid ID) | id = 203| Error Message |  | |
| 10 | Print All Products | Print Chosen | 4 products listed |All products printed|Test successful"C:\Users\Kai\Desktop\Github\BlueJ-Part-A\app05-stock\Printall test"  |
| 11 | Deliver Product | id = 112,<br/> amount = 8 | quantity = 8 |Products delivered| Test Successful "C:\Users\Kai\Desktop\Github\BlueJ-Part-A\app05-stock\Deliver test" |
| 12 | Deliver Product<br/>(-ve amount) | id = 112,<br/>amount = -4 | Error Message |  | |
| 13 | Sell Product | id = 112,<br/> amount = 2 | quantity = 6 | Products sold| |   
| 14 | Sell Product<br/>(> stock) | id = 112,<br/> amount = 10 | quantity = 0 |  | |   
| 15 | Sell Product<br/>(-ve quantity) | id = 112,<br/> quantity = -2 | Error Message |  | |   
| 16 | Search Product | name = "Samsung" | 1 Product Listed |  | |
| 17 | Low Stock | amount = 2 | 3 Products Listed | Displayed products low on stock|Test Succesful"C:\Users\Kai\Desktop\Github\BlueJ-Part-A\app05-stock\Lowstock test" |


Evaluation:
Overall I was able to create a Stock app menu which was able to print all of the products in the stock manager class as well as be able to add a product with a new name and new id. I also made it so I can remove a product by typing's its id and I'm able to remove any product by typing it's id and quit the menu with the quit command. 