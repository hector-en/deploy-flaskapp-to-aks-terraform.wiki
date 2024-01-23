# Delivery Date Feature Documentation
## Overview

The `delivery_date` feature adds a new column to the `orders` table in our Azure SQL Database. This column stores the expected delivery date for each order, providing customers with an estimated timeline for their orders.

## Prerequisites
### ODBC Driver 18 for SQL Server (Ubuntu)
If you are using Ubuntu, before implementing this feature, ensure that you have installed the correct ODBC Driver for SQL Server on your system. As it is not included in the apt package manager of Version 22.04 yet, you may need to install it manually for Ubuntu 22.04 using the commands below:
>
> ### Install ODBC Driver 18 for SQL Server for Ubuntu 18.04, 20.04
> ```bash
> apt-get update && apt-get install -y \
>   unixodbc unixodbc-dev odbcinst odbcinst1debian2 libpq-dev gcc && \
>   apt-get install -y gnupg && \
>   apt-get install -y wget && \
>   wget -qO- https://packages.microsoft.com/keys/microsoft.asc | apt-key add - && \
>   wget -qO- https://packages.microsoft.com/config/debian/10/prod.list > /etc/apt/sources.list.d/mssql-release.list && \
>   apt-get update && \
>   ACCEPT_EULA=Y apt-get install -y msodbcsql18 && \
>   apt-get purge -y --auto-remove wget && \
>   apt-get clean; \
> ```
> ### Install ODBC Driver 18 for SQL Server for Ubuntu 22.04
> ```bash
> apt-get update && apt-get install -y \
>   unixodbc unixodbc-dev odbcinst odbcinst1debian2 libpq-dev gcc && \
>   curl -sS https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor | tee /etc/apt/trusted.gpg.d/mssql.gpg > /dev/null && \
>   curl https://packages.microsoft.com/config/ubuntu/22.04/prod.list > /etc/apt/sources.list.d/mssql-release.list && \
>   sudo apt-get update && \
>   ACCEPT_EULA=Y sudo apt-get install -y msodbcsql18; \
> ```

These commands will add Microsoft's official package repository, update your package list, and install the ODBC Driver for Ubuntu (18.04/20.04/22.04).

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



## Including the Feature

This feature was previously removed due to changes in project requirements. If you want to reintroduce this feature, you can merge the branch that contains these changes back into your main branch. The branch name is `feature/add-delivery-date`.

Here are the steps to bring back the feature into the application:

```bash
# Navigate to your project directory
cd your-project-directory

# Switch to the branch that contains the delivery_date feature
git checkout feature/add-delivery-date

# Merge this branch into your main branch
git checkout main
git merge feature/add-delivery-date

# Push the changes to your remote repository
git push origin main
```

## Removing the Feature

If you need to remove this feature from your application, you have two options: using `git revert` or `git reset --hard`.

### Using git revert

This method creates a new commit that undoes the changes made in a specific commit, preserving the history of your project.

```bash
# Navigate to your project directory
cd your-project-directory

# Create a new branch and switch to it
git checkout -b revert-feature-01-to-commit-hash

# Revert the commit that introduced the delivery_date feature
# all commits after commit-hash up to and including the latest commit (HEAD)
# Replace 'commit_hash' with the hash of the commit that needs to be reverted
git revert --no-commit commit_hash..HEAD

# Commit the changes
git commit -m "Reverted to state of commit commit-hash"

# Push this new branch to your remote repository
git push origin revert-feature-01-to-commit-hash

# (Optinal) Merge this branch into your main branch, if you want the changes to be reflected in main.
git checkout main
git merge revert-feature-01-to-commit-hash

# (Optional) Push the changes to your remote repository
git push origin main
```

### Using git reset --hard


This method discards all commits after the commit you're resetting to, returning your project to the exact state it was in at that commit. Be careful when using this command as it cannot be undone.


```bash
# Navigate to your project directory
cd your-project-directory

# Reset your current HEAD to the specified commit
# Replace 'commit_hash' with the hash of the commit you want to reset to
git reset --hard commit_hash

# Push the changes to your remote repository
git push origin main --force
```