# ByteBites Spec

## Overview
Backend logic for a campus food ordering app written in Python.
No authentication, no database, no features outside this spec.

---

## Candidate Classes

### `MenuItem`
Represents a single item available for purchase at a food station.

**Attributes:**
- `item_id: str` — unique identifier
- `name: str` — display name
- `price: int` — cost in pennies
- `category: str` — e.g. `"entree"`, `"side"`, `"drink"`, `"dessert"`
- `available: bool` — whether the item can currently be ordered

**Methods:**
- `__repr__() -> str` — human-readable summary

---

### `FoodStation`
Represents a campus dining location that offers a set of menu items.

**Attributes:**
- `station_id: str` — unique identifier
- `name: str` — display name (e.g. `"Pizza Corner"`, `"Grill House"`)
- `menu: list[MenuItem]` — items offered at this station
- `is_open: bool` — whether the station is currently accepting orders

**Methods:**
- `get_available_items() -> list[MenuItem]` — returns only items where `available=True`
- `find_item(item_id: str) -> MenuItem | None` — looks up an item by ID
- `add_item(item: MenuItem) -> None`
- `remove_item(item_id: str) -> bool`

---

### `CartItem`
A `MenuItem` placed in a cart, with a quantity attached.

**Attributes:**
- `item: MenuItem`
- `quantity: int`

**Methods:**
- `subtotal() -> float` — `item.price * quantity`

---

### `Cart`
A collection of `CartItem`s being assembled before checkout.

**Attributes:**
- `items: list[CartItem]`

**Methods:**
- `add(item: MenuItem, quantity: int = 1) -> None` — adds or increments an existing entry
- `remove(item_id: str) -> bool` — removes an entry entirely
- `total() -> float` — sum of all `CartItem.subtotal()` values
- `is_empty() -> bool`
- `clear() -> None`

---

### `Order`
A finalized snapshot of a cart submitted by a customer.

**Attributes:**
- `order_id: str` — unique identifier (e.g. auto-incremented or UUID)
- `customer_name: str`
- `station: FoodStation`
- `items: list[CartItem]` — copied from cart at checkout time
- `status: str` — one of `"pending"`, `"preparing"`, `"ready"`, `"picked_up"`
- `total: float` — computed at creation

**Methods:**
- `advance_status() -> str` — moves `status` forward one step and returns the new status
- `__repr__() -> str`

---

### `OrderQueue`
Manages the list of active orders at a food station, in FIFO order.

**Attributes:**
- `station: FoodStation`
- `queue: list[Order]`

**Methods:**
- `enqueue(order: Order) -> None`
- `next_order() -> Order | None` — returns and removes the front order
- `peek() -> Order | None` — returns front order without removing
- `pending_count() -> int`
- `get_orders_by_status(status: str) -> list[Order]`

---

### `ByteBitesApp`
Top-level coordinator that ties stations and orders together.

**Attributes:**
- `stations: list[FoodStation]`
- `orders: list[Order]` — all orders ever placed (history)
- `queues: dict[str, OrderQueue]` — keyed by `station_id`

**Methods:**
- `add_station(station: FoodStation) -> None`
- `get_station(station_id: str) -> FoodStation | None`
- `place_order(customer_name: str, station_id: str, cart: Cart) -> Order | None`
- `get_order(order_id: str) -> Order | None`
- `get_all_orders_for_station(station_id: str) -> list[Order]`