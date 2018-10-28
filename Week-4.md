## Week 4

Covered this week:

Learning Objectives:
- jQuery
- Start Web Application Development
- [ ] Code examples covered

## Pre-reading Quiz
[Week 4 Pre-reading Quiz](https://drive.google.com/a/monash.edu/file/d/1cPc1FYKTkhLwkcXdD3PIgw9NWiEafyym/view?usp=sharing)

## Resources
[Alexandria Repository](https://www.alexandriarepository.org/module/week-4-advanced-express-js/)

## Lab 3
You are required to build a web application that represents a warehouse management system.

Specifications are:
- It’s DB is implemented as an array of items (objects)
- It uses Express.js as a middleware
- Each item has four attributes: id, name, quantity, price
the id for the new items is auto-generated.
    - HINT: use Math.random() method.
    - Example: let newId= Math.round(Math.random()*1000)

- it offers the following operations:
    - add a new item to the warehouse through the URL.
        - E.g: http://localhost:8080/newItem/Tv/20/1500
        - Object {id:348, name:’TV’, quantity:20, price:1500} should be saved in the DBList all items

- List all items
    - The output should have five columns: id, name, quantity, price, and cost (quantity * price)
        - HINT: use function generateList as a reference
        - URL: http://localhost:8080/listAllItems

- delete an item
    - URL: http://localhost:8080/deleteItem/938, where 938 is the id of the item that should be deleted
- get warehouse value:
    - URL: http://localhost:8080/totalValue
    - where the warehouse value is equal to ∑n0item.quantity∗item.price for all n items in the array DB

**Bonus:  use express.Router() to separate the routes in a different file.**