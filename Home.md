# Components
* **Product** - Show a product, select attributes and add to cart. 
* **Catalog (including Filter, Sort and Search)** - Show grid of products, filter menu, sort menu, search bar.
* **Cart** - Show products in cart, their prices and quantities.
* **Checkout** - Includes Cart component, Customer component. Implements one-page-checkout approach. Let Customer select Carrier, Payment method. 
* **Customer (extended Rainlab.User Account Component)** - Extension with invoicing and delivery data. 

# Controllers features
* **Orders**
    * Status of the order
    * Order post manipulation
    * Invoice and storno invoice generator
* **Products**
    * Image gallery for product
    * Variant widget(with feature to group by variant(ex. Color) on front-end)
    * Image variant manipulation(add profile image and subset of images)
* **Customers**
* **Settings**
    * **Categories**
    * **Carriers and Payment methods**
    * **Attributes**
