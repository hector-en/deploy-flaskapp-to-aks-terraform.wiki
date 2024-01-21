# Delivery Date Feature Documentation

## Overview

The `delivery_date` feature adds a new column to the `orders` table in our Azure SQL Database. This column stores the expected delivery date for each order, providing customers with an estimated timeline for their orders.

## For Developers

### Database Changes

A new column named `delivery_date` of type `DateTime` was added to the `orders` table. This column can be `NULL`, indicating that a delivery date has not been set.

```python
class Order(Base):
    __tablename__ = 'orders'
    # ... other columns ...
    delivery_date = Column('Delivery Date', DateTime)
```

### Application Changes


The application's order creation logic was updated to include the delivery_date field. When a new order is created, the delivery_date value is retrieved from the form submission and included in the new Order object.


```python
@app.route('/add_order', methods=['POST'])
def add_order():
    # ... other form inputs ...
    delivery_date = request.form['delivery_date']

    new_order = Order(
        # ... other attributes ...
        delivery_date=delivery_date
    )
```

The `order.html` template was also updated to display the `delivery_date` value in the `orders` table.
```html
<table>
    <tr>
        <!-- ... other headers ... -->
        <th>Delivery Date</th>
    </tr>
    {% for order in orders %}
        <tr>
            <!-- ... other data cells ... -->
            <td>{{ order.delivery_date }}</td>
        </tr>
    {% endfor %}
</table>
```
amd to include a `delivery_date` input field in the order submission form.
```html
<form method="post" action="/add_order">
    <!-- ... other form inputs ... -->
    <label for="delivery_date">Delivery Date:</label>
    <input type="date" id="delivery_date" name="delivery_date">
    <!-- ... other form inputs ... -->
</form>
```


## For End-Users


When placing an order, you will now see a new field labeled "Delivery Date". You can use this field to specify your preferred delivery date for the order.



In your order history, you will see a new column titled "Delivery Date". This column displays the expected delivery date for each of your orders.



## Reverting the Feature


This feature was later reverted due to changes in project requirements. To reintroduce this feature, you can revert the commit that undid these changes. The commit hash for the revert commit is b12e5580395f4020c1219f72e6ea48953391440d from the main branch. 
