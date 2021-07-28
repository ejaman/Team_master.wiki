Welcome to the Team_master wiki!
<br>
장고 CRUD 페이지

First, we will create a website with Django.
What we want to make is a inventory management system like 배달의 민족(Baemin)’s B-mart.
By this system, we can manage sales and inventory.
*B-Mart is a food/ingredient delivery system made by 배달의 민족(Baemin). When you order, delivery man delivers ingredients and convenient foods within an hour. (It is like a delivered convenience store/mart. They(baemin) put small warehouses throughout the city and deliver goods from there.) 

<br>
Through this, people will be able to buy food faster and more conveniently.  Especially, during Corona pandemic, people can buy things in non-face-to-face by this system.
<br>
<br>
1.
Verified users can check lists of orders and managers on the dashboard page. User can update orders on the order list. User can also delete orders after receiving delete confirmation. On the manager page, user can create Order and manage Products. User can create, update and delete products on this page. It also requires confirmation before delete products. On the Inventory page, user can also do the CRUD actions.

2.First, i made ‘login page’ using Django’s authenticate system. Django has basically built-in authentication and a User Model itself. The reason I used this method is that I couldn't create a membership page due to the project setting, which is a site that only administrators can see.

As you can see, you can log in to the database with the new id and pw only with the registered ID and PW.

3.Orders can be placed on the manager's page as the manager's authority. We created an order create form to list up to ten input windows using the inlineformset function.
The same order form is used, but the content included is specified differently by function (update or create) and the inline form is used, indicating that the entry form is different from the update.

4.To implement the search function with the 'django_filters.FilterSet' , we created filters.py and added it to the manager function of view.py. All other contents of the manager table and the order table are included.

5.*JavaScript
When a user update or delete inventory item, the script ‘update/delete id: *’ appears to check one more time.
  

We failed to link the order table with the inventory table. 
Initially, our plan was made the inventory page automatically modified when the order came in and out, but when the table connecting is failed, we added a add item page to modify inventory page manually. (initial: if product 카프리썬 is ordered-> in inventory list, 카프리썬 is automatically added)
But for now we can calculate the current amount of inventory.

but we can not automatically add new item on inventory list by order.
In add page, a pop-up window with a product list and filters has been added so that user can check products before add item on the list(inventory).
In adding page, the manager should add an order to the add page of the inventory as the concept of approval for one part. When you select the product name and order, it automatically calculates the current_amount after receiving how many orders were placed.
 
Filter and filter result
 

 

*graph 
We also try to make visualization part but we couldn’t finish it.


