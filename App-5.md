Testing
### Black Box Testing (10 marks)
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add Product | id = 111,<br/> Name = "Samsung Galaxy S10" | Product added |Product added  |Test successful "C:\Users\Kai\Desktop\Github\BlueJ-Part-A\app05-stock\Adding test"|
| 02 | Add Product | id = 112,<br/> Name = "Samsung Galaxy S20" | Product added |Product added |Test successful |
| 03 | Add Product | id = 113,<br/> Name = "Apple iPhone 11" | Product added |Product added |Test successful |
| 04 | Add Product | id = 114,<br/> Name = "Apple iPhone 12" | Product added |Product added  |Test successful|
| 05 | Add Product | id = 115,<br/> Name = "Motorola G9 Plus" | Product added |Product added |Test successful|
| 06 | Add Product<br/>(duplicate ID) | id = 103,<br/> name = "New Product" | Error Message | No product added  |When a new product is added it automatically gets an unique ID |
| 07 | Add Product<br/>(blank name) | id = 116,<br/> name = "" | Error Message |No product is added  |Cannot give only ID a name can be given which would then give a unique ID but not vicevera |
| 08 | Remove Product | id = 113| Product removed | Product removed | Test successful "C:\Users\Kai\Desktop\Github\BlueJ-Part-A\app05-stock\Remove test"|
| 09 | Remove Product<br/>(invalid ID) | id = 203| Error Message |Couldn't remove a product which isn't there|Test successful "C:\Users\Kai\Desktop\Github\BlueJ-Part-A\app05-stock\Remove a product which doesn't exist test" |
| 10 | Print All Products | Print Chosen | 4 products listed |All products printed|Test successful"C:\Users\Kai\Desktop\Github\BlueJ-Part-A\app05-stock\Printall test"  |
| 11 | Deliver Product | id = 112,<br/> amount = 8 | quantity = 8 |Products delivered| Test Successful "C:\Users\Kai\Desktop\Github\BlueJ-Part-A\app05-stock\Deliver test" |
| 12 | Deliver Product<br/>(-ve amount) | id = 101,<br/>amount = -4 | Error Message |"Product delivered"| Claims product is delivered however there is a test saying its a - amount before and the total doesn't change "C:\Users\Kai\Desktop\Github\BlueJ-Part-A\app05-stock\Deliver - amount test" |
| 13 | Sell Product | id = 112,<br/> amount = 2 | quantity = 6 | Products cannot be sold| Products arent sold even though there's stock for it "C:\Users\Kai\Desktop\Github\BlueJ-Part-A\app05-stock\selling test" |   
| 14 | Sell Product<br/>(> stock) | id = 112,<br/> amount = 10 | quantity = 0 |Products not sold|Test successful "C:\Users\Kai\Desktop\Github\BlueJ-Part-A\app05-stock\selling test"  |   
| 15 | Sell Product<br/>(-ve quantity) | id = 112,<br/> quantity = -2 | Error Message |Doesn't sell |Test successful "C:\Users\Kai\Desktop\Github\BlueJ-Part-A\app05-stock\selling test"|   
| 16 | Search Product | name = "Samsung" | 1 Product Listed |Could not work  |N/A|
| 17 | Low Stock | amount = 2 | 3 Products Listed | Displayed products low on stock|Test Succesful"C:\Users\Kai\Desktop\Github\BlueJ-Part-A\app05-stock\Lowstock test" |


Evaluation:
Overall I was able to create a Stock app menu which was able to print all of the products in the stock manager class as well as be able to add a product with a new name and new id. I also made it so I can remove a product by typing's its id and I'm able to remove any product by typing it's id, sell a product and see which products are low on stock and quit the menu with the quit command. I sadly could not get my restock and my search methods to work when I tried to implement them however I attempted it and will go back to fix these mistakes and then do the relevant testing when they're completed. With testing most of them came out successful however a few of them did not and in the future when I fix my issue with restock and search I will then do the testing again and correct it from what it was to what it should be.