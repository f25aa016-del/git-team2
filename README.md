# git-team2
チーム開発
-- データベース作成
CREATE DATABASE printing_management;

USE printing_management;

-- 顧客情報
CREATE TABLE customers (
    customer_id INT AUTO_INCREMENT PRIMARY KEY,
    customer_name VARCHAR(100) NOT NULL,
    contact_person VARCHAR(50),
    department VARCHAR(50),
    postal_code VARCHAR(10),
    address VARCHAR(255),
    phone_number VARCHAR(20),
    email VARCHAR(100),
    payment_terms VARCHAR(50),
    notes TEXT
);

-- 商品マスタ
CREATE TABLE products (
    product_id INT AUTO_INCREMENT PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL,
    category VARCHAR(50),
    size VARCHAR(20),
    paper_type VARCHAR(50),
    print_method VARCHAR(50),
    unit_price DECIMAL(10,2),
    processing_fee DECIMAL(10,2),
    outsource_fee DECIMAL(10,2),
    notes TEXT
);

-- 案件情報
CREATE TABLE projects (
    project_id INT AUTO_INCREMENT PRIMARY KEY,
    customer_id INT NOT NULL,
    project_name VARCHAR(100) NOT NULL,
    order_date DATE,
    delivery_date DATE,
    status VARCHAR(30),
    sales_person VARCHAR(50),
    description TEXT,

    CONSTRAINT fk_project_customer
        FOREIGN KEY (customer_id)
        REFERENCES customers(customer_id)
);

-- 見積情報
CREATE TABLE quotations (
    quotation_id INT AUTO_INCREMENT PRIMARY KEY,
    project_id INT NOT NULL,
    quotation_date DATE,
    quotation_amount DECIMAL(12,2),
    valid_until DATE,
    remarks TEXT,

    CONSTRAINT fk_quotation_project
        FOREIGN KEY (project_id)
        REFERENCES projects(project_id)
);

-- 受注情報
CREATE TABLE orders (
    order_id INT AUTO_INCREMENT PRIMARY KEY,
    project_id INT NOT NULL,
    quotation_id INT,
    order_date DATE,
    order_amount DECIMAL(12,2),
    approver VARCHAR(50),

    CONSTRAINT fk_order_project
        FOREIGN KEY (project_id)
        REFERENCES projects(project_id),

    CONSTRAINT fk_order_quotation
        FOREIGN KEY (quotation_id)
        REFERENCES quotations(quotation_id)
);

-- 製造実績
CREATE TABLE production_results (
    production_id INT AUTO_INCREMENT PRIMARY KEY,
    order_id INT NOT NULL,
    start_date DATE,
    end_date DATE,
    operator_name VARCHAR(50),
    quantity INT,
    defective_quantity INT DEFAULT 0,

    CONSTRAINT fk_production_order
        FOREIGN KEY (order_id)
        REFERENCES orders(order_id)
);

-- 出荷情報
CREATE TABLE shipments (
    shipment_id INT AUTO_INCREMENT PRIMARY KEY,
    order_id INT NOT NULL,
    shipment_date DATE,
    carrier VARCHAR(50),
    tracking_number VARCHAR(50),
    destination VARCHAR(255),

    CONSTRAINT fk_shipment_order
        FOREIGN KEY (order_id)
        REFERENCES orders(order_id)
);