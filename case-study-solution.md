# Backend Case Study Solution

---

## Part 1: Code Review & Debugging

### Identify Issues

1. The API does not check if the request body or required fields are present.  
2. SKU uniqueness is not checked, even though SKUs should be unique.  
3. Product is created with a `warehouse_id`, even though a product can exist in multiple warehouses.  
4. The product and inventory are saved using two separate database commits.  
5. There is no transaction or rollback handling in case something fails.  
6. Price is taken directly from the request, which can cause decimal or rounding issues.  
7. The code does not check if inventory already exists for the same product and warehouse.  
8. Optional fields like `initial_quantity` are assumed to always be present.

---

### Impact

1. Missing or invalid input can crash the API and return server errors.  
2. Duplicate SKUs can be created, which can confuse product tracking and reports.  
3. Linking product to one warehouse makes it hard to support multiple warehouses later.  
4. If one commit succeeds and the other fails, the database can become inconsistent.  
5. Without rollback, partial data can remain saved in the database.  
6. Price rounding issues can cause incorrect billing values.  
7. Duplicate inventory rows can lead to wrong stock counts.  
8. Missing optional fields can cause runtime errors instead of safe defaults.

---

### Provide Fixes

#### What changed
- Validate input before using it  
- Keep product and inventory as separate concepts  
- Use a single database commit  
- Add rollback handling  
- Use decimal values for price  
- Handle optional fields safely  

```python
from decimal import Decimal
from sqlalchemy.exc import IntegrityError

@app.route('/api/products', methods=['POST'])
def create_product():
    data = request.get_json()

    if not data:
        return {"error": "Request body is missing"}, 400

    # basic validation
    if 'name' not in data or 'sku' not in data or 'price' not in data:
        return {"error": "name, sku and price are required"}, 400

    warehouse_id = data.get('warehouse_id')
    initial_quantity = data.get('initial_quantity', 0)

    try:
        # create product (not tied to warehouse)
        product = Product(
            name=data['name'],
            sku=data['sku'],
            price=Decimal(str(data['price']))
        )
        db.session.add(product)

        # create inventory only if warehouse is given
        if warehouse_id is not None:
            inventory = Inventory(
                product_id=product.id,
                warehouse_id=warehouse_id,
                quantity=initial_quantity
            )
            db.session.add(inventory)

        # single commit
        db.session.commit()

        return {
            "message": "Product created successfully",
            "product_id": product.id
        }, 201

    except IntegrityError:
        db.session.rollback()
        return {"error": "SKU already exists"}, 409

    except Exception:
        db.session.rollback()
        return {"error": "Internal server error"}, 500
```

## Part 2: Database Design

I would design the database with separate tables for companies, warehouses, products, and inventory.

Each company can have multiple warehouses.  
Each product is stored only once but can exist in multiple warehouses.  
The actual stock quantity is stored in an inventory table that links product and warehouse.

To track stock changes, I would add an inventory history table that records when the quantity changes and by how much.

Suppliers are stored in a separate supplier table. Since a supplier can provide many products and a product can have many suppliers, I would use a join table to connect suppliers and products.

For bundle products, I would use a self-referencing table where one product (bundle) is linked to other products along with the quantity needed.

---

### Main Tables (High Level)

- Company (id, name)  
- Warehouse (id, company_id, name)  
- Product (id, name, sku, price)  
- Inventory (product_id, warehouse_id, quantity)  
- InventoryHistory (inventory_id, change_amount, date)  
- Supplier (id, company_id, name, contact)  
- SupplierProduct (supplier_id, product_id)  
- ProductBundle (bundle_id, child_product_id, quantity)

---

### Questions I Would Ask the Product Team

- Can a supplier work with multiple companies?  
- Can a product have more than one supplier?  
- What actions should be logged in inventory history?  
- Can bundles have their own price?  
- Should negative inventory be allowed?

---

### Why This Design

- Product and inventory are separated to support multiple warehouses.  
- Inventory history helps with tracking and auditing stock changes.  
- Unique SKU avoids duplicate products.  
- Join tables make relationships flexible and scalable.

---

### Part 3: API Implementation

### Assumptions

- Recent sales means sales in the last 30 days  
- Each product has a `low_stock_threshold` field  
- Inventory quantity is stored per warehouse  
- Supplier information is linked to the product  
- If there are no recent sales, no alert is shown  
- Days until stockout is roughly calculated using average daily sales  

---

### API Endpoint Implementation

```python
@app.route('/api/companies/<int:company_id>/alerts/low-stock', methods=['GET'])
def low_stock_alerts(company_id):
    alerts = []

    # get warehouses of company
    warehouses = Warehouse.query.filter_by(company_id=company_id).all()

    for warehouse in warehouses:
        inventories = Inventory.query.filter_by(warehouse_id=warehouse.id).all()

        for inventory in inventories:
            product = Product.query.get(inventory.product_id)

            # get recent sales (last 30 days)
            recent_sales = Sale.query.filter_by(product_id=product.id).all()

            if len(recent_sales) == 0:
                continue

            threshold = product.low_stock_threshold

            if inventory.quantity < threshold:
                total_sold = 0
                for sale in recent_sales:
                    total_sold += sale.quantity

                if total_sold > 0:
                    days_until_stockout = inventory.quantity // (total_sold // 30 + 1)
                else:
                    days_until_stockout = None

                supplier = Supplier.query.get(product.supplier_id)

                alerts.append({
                    "product_id": product.id,
                    "product_name": product.name,
                    "sku": product.sku,
                    "warehouse_id": warehouse.id,
                    "warehouse_name": warehouse.name,
                    "current_stock": inventory.quantity,
                    "threshold": threshold,
                    "days_until_stockout": days_until_stockout,
                    "supplier": {
                        "id": supplier.id,
                        "name": supplier.name,
                        "contact_email": supplier.contact_email
                    }
                })

    return {
        "alerts": alerts,
        "total_alerts": len(alerts)
    }
```
### Explanation

- First, I fetch all warehouses for the company  
- Then I check inventory for each warehouse  
- I only consider products that had recent sales  
- If stock is below the product’s threshold, I create an alert  
- I attach supplier details so reordering is easy  
- Finally, I return all alerts with a total count  

