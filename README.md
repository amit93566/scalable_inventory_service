## Inventory Service (inventory-service/)
- Technology: Node.js + Express + MySQL
- Port: 3002
- Database: MySQL (Port 3308)
- Purpose: Inventory management, reservations, warehouse selection

## Prerequisites

- **Node.js** >= 20.x
- **Docker** & **Docker Compose** (for databases)
- **MySQL** client (optional, for direct DB access)
- **Git**

## Service Setup

Start the database:

```bash
cd ../inventory-service
docker-compose up -d 
```

Wait for database to be ready, then setup

```bash
# Connect to database
docker exec -it inventory-db mysql -uroot -pchima1234

# Run the SQL script
CREATE DATABASE IF NOT EXISTS inventory_db;
USE inventory_db;

DROP TABLE IF EXISTS inventory;
CREATE TABLE inventory (
    inventory_id BIGINT PRIMARY KEY,
    product_id BIGINT NOT NULL,
    warehouse VARCHAR(50) NOT NULL,
    on_hand INT NOT NULL DEFAULT 0,
    reserved INT NOT NULL DEFAULT 0,
    updated_at TIMESTAMP NULL DEFAULT NULL,
    CONSTRAINT uni_product_warehouse UNIQUE (product_id, warehouse),
    INDEX idx_product_id (product_id),
    INDEX idx_warehouse (warehouse)
);

CREATE TABLE inventory_movements (
  movement_id INT AUTO_INCREMENT PRIMARY KEY,
  product_id INT NOT NULL,
  sku VARCHAR(50) NULL,
  warehouse VARCHAR(50) NOT NULL,
  movement_type ENUM('RESERVE', 'RELEASE', 'SHIP', 'ADJUST') NOT NULL,
  quantity INT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  reference_order_id INT NULL,
  notes TEXT
);

CREATE TABLE reservations (
  reservation_id INT AUTO_INCREMENT PRIMARY KEY,
  order_id INT NOT NULL,
  product_id INT NOT NULL,
  sku VARCHAR(50) NULL,
  warehouse VARCHAR(50) NOT NULL,
  quantity INT NOT NULL,
  idempotency_key VARCHAR(255) NOT NULL,
  reserved_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP NOT NULL,
  status ENUM('ACTIVE', 'EXPIRED', 'CONFIRMED', 'RELEASED') DEFAULT 'ACTIVE',
  UNIQUE KEY (order_id, idempotency_key, product_id),
  INDEX idx_expires_at (expires_at, status),
  INDEX idx_order_id (order_id),
  INDEX idx_idempotency_key (idempotency_key)
);


INSERT INTO inventory (inventory_id, product_id, warehouse, on_hand, reserved, updated_at) VALUES
(1, 1, 'WH1', 31, 0, '2023-11-02 20:05:59'),

SELECT 'Total rows inserted:', COUNT(*) FROM inventory;
SELECT * FROM inventory LIMIT 10;
```

## API Endpoints

### POST /v1/inventory/reserve
- **Purpose**: Reserve inventory with idempotency
- **Headers**: `Idempotency-Key` (required)
- **Response**: `RESERVED` or `PARTIAL` status

### POST /v1/inventory/reserve/confirm
- **Purpose**: Confirm reservations after payment
- **Updates**: `status = 'CONFIRMED'`

### POST /v1/inventory/release
- **Purpose**: Release reservations (payment failed/canceled)
- **Updates**: `status = 'RELEASED'` and releases inventory

### POST /v1/inventory/reaper/expired
- **Purpose**: Cleanup expired reservations
- **Schedule**: Should be called every 5 minutes
- **Action**: Releases expired reservations and inventory
