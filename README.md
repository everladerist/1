# 1
Это мой первый проект, ER-диаграмма и ее скрипт.
Возможны ошибки, просьба указать на них.
При разработке для анализа был использован ChatGPT и Claude (НЕ ВАЙБКОДИНГ!)
------------------------------------------------------------------------------
Схема БД для ПВЗ
СУБД: PostgreSQL
------------------------------------------------------------------------------
--------------------------------Справочники-----------------------------------
CREATE TABLE order_statuses (
    order_status_id  SERIAL PRIMARY KEY,
    name              VARCHAR(50) NOT NULL,
    description       TEXT
);
 
CREATE TABLE receiving_statuses (
    receiving_status_id  SERIAL PRIMARY KEY,
    name                   VARCHAR(50) NOT NULL,
    description            TEXT
);
 
CREATE TABLE shipping_statuses (
    shipping_status_id  SERIAL PRIMARY KEY,
    name                  VARCHAR(50) NOT NULL,
    description           TEXT
);
 
CREATE TABLE payment_methods (
    payment_method_id  SERIAL PRIMARY KEY,
    name                 VARCHAR(50) NOT NULL,
    description          TEXT
);
CREATE TABLE positions (
    position_id  SERIAL PRIMARY KEY,
    name          VARCHAR(100) NOT NULL,
    description   TEXT
);
--------------------------------Склад и товары -------------------------------
CREATE TABLE warehouses (
    warehouse_id  SERIAL PRIMARY KEY,
    address        VARCHAR(255) NOT NULL,
    capacity       INTEGER CHECK (capacity >= 0)
);
 
CREATE TABLE products (
    product_id   SERIAL PRIMARY KEY,
    name          VARCHAR(255) NOT NULL,
    barcode       VARCHAR(50)  NOT NULL UNIQUE,
    price         NUMERIC(10,2) NOT NULL CHECK (price >= 0),
    description   TEXT
);
--------------------------------Сотрудники-------------------------------------
CREATE TABLE employees (
    employee_id   SERIAL PRIMARY KEY,
    fio            VARCHAR(255) NOT NULL,
    birth_date     DATE,
    schedule       VARCHAR(100),
    warehouse_id   INTEGER NOT NULL REFERENCES warehouses(warehouse_id) ON DELETE RESTRICT,
    position_id    INTEGER NOT NULL REFERENCES positions(position_id) ON DELETE RESTRICT
);
-------------------------------Остаток товара на складе------------------------
CREATE TABLE warehouse_stock (
    warehouse_id     INTEGER NOT NULL REFERENCES warehouses(warehouse_id) ON DELETE CASCADE,
    product_id       INTEGER NOT NULL REFERENCES products(product_id) ON DELETE CASCADE,
    available_qty    INTEGER NOT NULL DEFAULT 0 CHECK (available_qty >= 0),
    reserved_qty     INTEGER NOT NULL DEFAULT 0 CHECK (reserved_qty >= 0),
    in_transit_qty   INTEGER NOT NULL DEFAULT 0 CHECK (in_transit_qty >= 0),
    PRIMARY KEY (warehouse_id, product_id)
);
------------------------------Клиенты и заказы----------------------------------
(Возможна частичная выдача)
CREATE TABLE clients (
    client_id     SERIAL PRIMARY KEY,
    fio            VARCHAR(255) NOT NULL,
    phone          VARCHAR(20) NOT NULL UNIQUE
);
 
CREATE TABLE orders (
    order_id            SERIAL PRIMARY KEY,
    client_id            INTEGER NOT NULL REFERENCES clients(client_id) ON DELETE RESTRICT,
    employee_id          INTEGER NOT NULL REFERENCES employees(employee_id) ON DELETE RESTRICT,
    order_status_id      INTEGER NOT NULL REFERENCES order_statuses(order_status_id) ON DELETE RESTRICT,
    payment_method_id    INTEGER NOT NULL REFERENCES payment_methods(payment_method_id) ON DELETE RESTRICT,
    date_created          TIMESTAMP NOT NULL DEFAULT now(),
    date_issued           TIMESTAMP  -- NULL, пока заказ не выдан
);
CREATE TABLE order_items (
    order_id          INTEGER NOT NULL REFERENCES orders(order_id) ON DELETE CASCADE,
    product_id        INTEGER NOT NULL REFERENCES products(product_id) ON DELETE RESTRICT,
    quantity          INTEGER NOT NULL CHECK (quantity > 0),
    order_status_id   INTEGER NOT NULL REFERENCES order_statuses(order_status_id) ON DELETE RESTRICT,
    PRIMARY KEY (order_id, product_id)
);
--------------------------Приёмка товара на склад--------------------------------
CREATE TABLE receivings (
    receiving_id        SERIAL PRIMARY KEY,
    warehouse_id          INTEGER NOT NULL REFERENCES warehouses(warehouse_id) ON DELETE RESTRICT,
    employee_id           INTEGER NOT NULL REFERENCES employees(employee_id) ON DELETE RESTRICT,
    receiving_status_id   INTEGER NOT NULL REFERENCES receiving_statuses(receiving_status_id) ON DELETE RESTRICT,
    time_start             TIMESTAMP NOT NULL DEFAULT now(),
    time_end                TIMESTAMP
);
 
CREATE TABLE receiving_items (
    receiving_id   INTEGER NOT NULL REFERENCES receivings(receiving_id) ON DELETE CASCADE,
    product_id      INTEGER NOT NULL REFERENCES products(product_id) ON DELETE RESTRICT,
    quantity        INTEGER NOT NULL CHECK (quantity > 0),
    PRIMARY KEY (receiving_id, product_id)
);
------------------------Отправка товара на склад----------------------------------
CREATE TABLE shipments (
    shipment_id         SERIAL PRIMARY KEY,
    warehouse_id          INTEGER NOT NULL REFERENCES warehouses(warehouse_id) ON DELETE RESTRICT,
    employee_id           INTEGER NOT NULL REFERENCES employees(employee_id) ON DELETE RESTRICT,
    destination            VARCHAR(255) NOT NULL,
    shipping_status_id    INTEGER NOT NULL REFERENCES shipping_statuses(shipping_status_id) ON DELETE RESTRICT,
    ship_time              TIMESTAMP NOT NULL DEFAULT now()
);
 
CREATE TABLE shipment_items (
    shipment_id   INTEGER NOT NULL REFERENCES shipments(shipment_id) ON DELETE CASCADE,
    product_id     INTEGER NOT NULL REFERENCES products(product_id) ON DELETE RESTRICT,
    quantity       INTEGER NOT NULL CHECK (quantity > 0),
    PRIMARY KEY (shipment_id, product_id)
);
-----------------------Индексы под частые запросы----------------------------------
CREATE INDEX idx_orders_client       ON orders(client_id);
CREATE INDEX idx_orders_employee     ON orders(employee_id);
CREATE INDEX idx_orders_status       ON orders(order_status_id);
CREATE INDEX idx_employees_warehouse ON employees(warehouse_id);
CREATE INDEX idx_receivings_warehouse ON receivings(warehouse_id);
CREATE INDEX idx_shipments_warehouse  ON shipments(warehouse_id);
