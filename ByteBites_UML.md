```mermaid
classDiagram
    class MenuItem {
        +str item_id
        +str name
        +int price
        +str category
        +bool available
        +set_price(price) None
        +set_available(available) None
        +__repr__() str
    }

    class FoodStation {
        +str station_id
        +str name
        +list~MenuItem~ menu
        +bool is_open
        +set_is_open(is_open) None
        +get_available_items() list~MenuItem~
        +find_item(item_id) MenuItem
        +add_item(item) None
        +remove_item(item_id) bool
    }

    class CartItem {
        +MenuItem item
        +int quantity
        +set_quantity(quantity) None
        +subtotal() float
    }

    class Cart {
        +list~CartItem~ items
        +add(item, quantity) None
        +remove(item_id) bool
        +total() float
        +is_empty() bool
        +clear() None
    }

    class Order {
        +str order_id
        +str customer_name
        +FoodStation station
        +list~CartItem~ items
        +str status
        +float total
        +advance_status() str
        +__repr__() str
    }

    note for Order "status: pending → preparing → ready → picked_up"

    class OrderQueue {
        +FoodStation station
        +list~Order~ queue
        +enqueue(order) None
        +next_order() Order
        +peek() Order
        +pending_count() int
        +get_orders_by_status(status) list~Order~
    }

    note for OrderQueue "next_order() and peek() return None if queue is empty"

    class ByteBitesApp {
        +list~FoodStation~ stations
        +list~Order~ orders
        +dict queues
        +add_station(station) None
        +get_station(station_id) FoodStation
        +place_order(customer_name, station_id, cart) Order
        +get_order(order_id) Order
        +get_all_orders_for_station(station_id) list~Order~
    }

    note for ByteBitesApp "get_station, get_order, place_order return None on failure"

    FoodStation "1" --> "many" MenuItem : menu
    CartItem --> MenuItem : wraps
    Cart "1" --> "many" CartItem : contains
    Order --> FoodStation : placed at
    Order "1" --> "many" CartItem : snapshot of
    OrderQueue --> FoodStation : manages
    OrderQueue "1" --> "many" Order : queues
    ByteBitesApp "1" --> "many" FoodStation : stations
    ByteBitesApp "1" --> "many" Order : history
    ByteBitesApp "1" --> "many" OrderQueue : queues
    ByteBitesApp ..> Cart : uses in place_order
```
