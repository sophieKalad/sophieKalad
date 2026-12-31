# Inventory management for an online bookshop

*Team project · Database systems · MySQL, Node.js and Express*

I worked on the SQL triggers, stored procedures, and admin tools for managing books and publishers. The key inventory problem was deciding when to request more copies and when to count them as available.

## Reordering a book

Suppose a book has 12 copies and a reorder threshold of 10. A sale of three copies takes the stock to nine. The database creates a pending publisher order when the stock crosses below the threshold. Those copies do not enter available stock until an administrator confirms delivery.

| Event | Expected behavior |
|---|---|
| Stock falls from 12 to 10 | No order yet. Stock is still at the threshold. |
| Stock falls from 10 to 9 | Create a pending order for the publisher. |
| An administrator confirms delivery | Add the ordered quantity to stock. |
| An administrator repeats the confirmation | Reject the duplicate without increasing stock again. |

The quantities above illustrate the rule. The trigger compares the previous and new stock levels, so a further sale while stock is already low does not itself cause another threshold crossing.

## Verification

The team’s recorded integration run passed 12 checks. The inventory checks covered negative stock, automatic replenishment, and duplicate confirmation. Browser checks also exercised the workflow through the admin interface.

Keeping these checks in the database protects inventory when an update comes from outside the web interface.
