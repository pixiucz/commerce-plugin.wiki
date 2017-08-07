# Components
* **Product** - Show a product, select attributes and add to cart. 
* **Catalog (including Filter, Sort and Search)** - Show grid of products, filter menu, sort menu, search bar.
* **Cart** - Show products in cart, their prices and quantities.
* **Checkout** - Includes Cart component, Customer component. Implements one-page-checkout approach. Let Customer select Carrier, Payment method. 
* **Customer (extended Rainlab.User Account Component)** - Extension with invoicing and delivery data. 

# Admin features
* **Orders**
    * Order list with posibility to create new order manually
    * Carrier and payment settings
    * Customer settings
    * Order products manipulation
    * Invoice and storno invoice generator
    * Stock management
* **Products**
    * Detail
    * Prices
    * Image gallery for product
    * Variant widget(with feature to group by variant(ex. Color) on front-end)
    * Image variant manipulation(add profile image and subset of images)
    * Stock management
* **Categories** - Tree category system with order
* **Customers** - User rainlab... plus extension for addresses and user history
* **Carriers and Payment methods** Create and set only post and on cash delivery
* **Taxes**
* Order workflow(via statuses)
    * Mail templates
    * Stock changes

****

# Future features
* Side-menu multi level
* Product category selector as vue-based tree widget
* Category has list with associated products
