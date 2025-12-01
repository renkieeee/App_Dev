# Photography Studio Booking System

A full-stack web application designed for managing photography studio bookings efficiently.

## Features

* **Staff Login:** Secure authentication for studio administrators.
* **Package Management:** View and manage available photography packages.
* **Public Booking:** Customers can book sessions without needing to create an account.
* **Dashboard:** Administrative overview of operations.
* **Customer Summary:** Detailed view of client booking information.

##  Tech Stack

* **Frontend:** Vue.js
* **Backend:** Node.js (Express)
* **Database:** MySQL

---

##  Setup & Installation

Follow these steps to get the project running on your local machine.


### 1. Main Directory File
```
npm install concurrently
```

### 2. Backend

```
cd backend
npm install
```

### 3. Frontend
```
cd frontend
npm install
```

### 4. Main Directory File
```
npm run dev
```


### 4. Database Configuration

Before running the application, you must set up the MySQL database. Open your MySQL client (like phpMyAdmin or Workbench) and run the following SQL script:

```sql
-- Create database
CREATE DATABASE IF NOT EXISTS shine_spot
  DEFAULT CHARACTER SET = utf8mb4
  DEFAULT COLLATE = utf8mb4_general_ci;
USE shine_spot;

-- ----------------------------
-- Table structure for users
-- ----------------------------
DROP TABLE IF EXISTS users;
CREATE TABLE users (
  id INT(11) NOT NULL AUTO_INCREMENT,
  firstName VARCHAR(100) DEFAULT NULL,
  lastName VARCHAR(100) DEFAULT NULL,
  phone VARCHAR(50) DEFAULT NULL,
  email VARCHAR(255) DEFAULT NULL,
  password VARCHAR(255) DEFAULT NULL,
  role VARCHAR(50) NOT NULL DEFAULT 'user',
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP(),
  PRIMARY KEY (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;

-- ----------------------------
-- Table structure for packages
-- ----------------------------
DROP TABLE IF EXISTS packages;
CREATE TABLE packages (
  package_id INT(10) UNSIGNED NOT NULL AUTO_INCREMENT,
  name VARCHAR(255) NOT NULL,
  description TEXT NOT NULL,
  duration_hour VARCHAR(100) NOT NULL,
  price DECIMAL(10,2) NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP(),
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP() ON UPDATE CURRENT_TIMESTAMP(),
  PRIMARY KEY (package_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;

-- ----------------------------
-- Table structure for bookings
-- ----------------------------
DROP TABLE IF EXISTS bookings;
CREATE TABLE bookings (
  bookingID INT(10) UNSIGNED NOT NULL AUTO_INCREMENT,
  referenceID VARCHAR(40) NOT NULL,
  firstName VARCHAR(120) NOT NULL,
  lastName VARCHAR(120) NOT NULL,
  phone VARCHAR(40) NOT NULL,
  email VARCHAR(180) NOT NULL,
  address TEXT DEFAULT NULL,
  date DATETIME NOT NULL,
  serviceName VARCHAR(200) NOT NULL,
  package_id INT(10) UNSIGNED NOT NULL,
  status ENUM('pending','confirmed','cancelled') NOT NULL DEFAULT 'pending',
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP(),
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP() ON UPDATE CURRENT_TIMESTAMP(),
  PRIMARY KEY (bookingID),
  UNIQUE KEY uniq_reference (referenceID),
  KEY idx_package (package_id),
  CONSTRAINT fk_bookings_package
    FOREIGN KEY (package_id) REFERENCES packages (package_id)
    ON DELETE RESTRICT ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
