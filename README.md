# Vehicle Rental Management System Database

## Project Overview

This project is a relational database design for a Vehicle Rental Management System.
It manages users, vehicles, bookings.

## Database Tables

1. Users
2. Vehicles
3. Bookings

## Queries Explanation

Query 1 – JOIN
Retrieve booking details with user and vehicle information.

Query 2 – EXISTS
Retrieve booking details with user and vehicle information which vehicle isn't booking yet.

Query 3 – WHERE  
Retrieve all available vehicles.

Query 4 – GROUP BY and HAVING  
Find total bookings per vehicle where bookings are more than 2.

CREATE TABLE users (
user_id SERIAL PRIMARY KEY,
name varchar(50) NOT NULL,
email varchar(50) UNIQUE NOT NULL,
password text NOT NULL,
phone_number varchar(20),
role varchar(10) CHECK (role IN ('admin', 'customer')) DEFAULT 'customer'
);

DROP TABLE users
INSERT INTO users (name, email, password, phone_number, role) VALUES
('Nabil Ahmed', 'nabil.ahmed@example.com', 'pass123', '01711111111', 'admin'),
('Rahim Uddin', 'rahim.uddin@example.com', 'pass123', '01722222222', 'customer'),
('Karim Hasan', 'karim.hasan@example.com', 'pass123', '01733333333', 'customer'),
('Ayesha Rahman', 'ayesha.rahman@example.com', 'pass123', '01744444444', 'customer'),
('Fatima Noor', 'fatima.noor@example.com', 'pass123', '01755555555', 'customer'),
('Tanvir Islam', 'tanvir.islam@example.com', 'pass123', '01766666666', 'customer'),
('Mehedi Hasan', 'mehedi.hasan@example.com', 'pass123', '01777777777', 'customer'),
('Sadia Khan', 'sadia.khan@example.com', 'pass123', '01788888888', 'customer'),
('Imran Hossain', 'imran.hossain@example.com', 'pass123', '01799999999', 'customer'),
('Jannat Akter', 'jannat.akter@example.com', 'pass123', '01611111111', 'customer'),
('Alice', 'alice@example.com', 'pass123', '01710000001', 'customer'),
('Bob', 'bob@example.com', 'pass123', '01710000002', 'customer'),
('Charlie', 'charlie@example.com', 'pass123', '01710000003', 'customer'),
('David', 'david@example.com', 'pass123', '01710000004', 'customer'),
('Emma', 'emma@example.com', 'pass123', '01710000005', 'customer'),
('Frank', 'frank@example.com', 'pass123', '01710000006', 'customer'),
('Grace', 'grace@example.com', 'pass123', '01710000007', 'customer'),
('Hannah', 'hannah@example.com', 'pass123', '01710000008', 'customer'),
('Ian', 'ian@example.com', 'pass123', '01710000009', 'customer'),
('Jack', 'jack@example.com', 'pass123', '01710000010', 'customer');

CREATE TABLE vehicles (
vehicle_id SERIAL PRIMARY KEY,
vehicle_name varchar(50) NOT NULL,
type varchar(10) CHECK (type IN ('car', 'bike', 'truck')) NOT NULL,
model varchar(20) NOT NULL,
registration_number varchar(20) UNIQUE NOT NULL,
rental_price_per_day numeric(10, 2) NOT NULL,
availability_status varchar(20) CHECK (
availability_status IN ('available', 'rented', 'maintenance')
) DEFAULT 'available'
);

DROP TABLE vehicles
INSERT INTO vehicles (vehicle_name, type, model, registration_number, rental_price_per_day, availability_status) VALUES
('Toyota Corolla', 'car', '2020', 'ABC-001', 50, 'available'),  
('Honda Civic', 'car', '2019', 'DEF-002', 55, 'available'),  
('Ford Ranger', 'truck', '2021', 'GHI-003', 80, 'maintenance'),  
('Yamaha R15', 'bike', '2023', 'JKL-004', 30, 'available'),  
('Suzuki GSX', 'bike', '2020', 'MNO-005', 25, 'available'),  
('Mitsubishi Pajero', 'car', '2021', 'PQR-006', 75, 'available'),  
('Tesla Model 3', 'car', '2022', 'STU-007', 100, 'rented'),  
('Kawasaki Ninja', 'bike', '2021', 'VWX-008', 35, 'available'),  
('Isuzu D-Max', 'truck', '2020', 'YZA-009', 70, 'available'),  
('Honda Accord', 'car', '2018', 'BCD-010', 45, 'available'),  
('Ford F-150', 'truck', '2020', 'EFG-011', 100, 'maintenance'),  
('Yamaha MT-15', 'bike', '2022', 'HIJ-012', 32, 'available'),  
('Nissan X-Trail', 'car', '2021', 'KLM-013', 65, 'available'),  
('Suzuki Swift', 'car', '2020', 'NOP-014', 50, 'available'),
('KTM Duke', 'bike', '2023', 'QRS-015', 28, 'available'),  
('Toyota Hilux', 'truck', '2021', 'TUV-016', 90, 'available'),
('Mazda CX-5', 'car', '2021', 'WXY-017', 60, 'available'),  
('Honda CB500', 'bike', '2020', 'ZAB-018', 27, 'available'),  
('Chevrolet Tahoe', 'truck', '2019', 'CDE-019', 95, 'maintenance'),  
('BMW 320i', 'car', '2022', 'FGH-020', 80, 'available');

-- vehicle_id 4 never booked
CREATE TABLE bookings (
booking_id SERIAL PRIMARY KEY,
user_id int NOT NULL REFERENCES users (user_id),
vehicle_id int NOT NULL REFERENCES vehicles (vehicle_id),
start_date DATE NOT NULL,
end_date DATE NOT NULL,
total_cost numeric(10, 2) NOT NULL,
booking_status varchar(20) CHECK (
booking_status IN ('pending', 'confirmed', 'completed', 'cancelled')
) DEFAULT 'pending'
);

DROP TABLE bookings
INSERT INTO bookings (user_id, vehicle_id, start_date, end_date, total_cost, booking_status) VALUES
(1, 1, '2023-10-01', '2023-10-05', 50*5, 'completed'),
(2, 2, '2023-10-03', '2023-10-04', 55*2, 'completed'),
(3, 3, '2023-10-05', '2023-10-07', 80*3, 'confirmed'),
(4, 6, '2023-11-01', '2023-11-03', 75*3, 'completed'),
(5, 7, '2023-11-05', '2023-11-07', 100*3, 'confirmed'),
(6, 8, '2023-12-01', '2023-12-02', 35*2, 'completed'),
(7, 9, '2023-12-03', '2023-12-05', 70*3, 'pending'),
(8, 10, '2023-12-06', '2023-12-09', 45*4, 'confirmed'),
(9, 13, '2023-12-10', '2023-12-12', 65*3, 'completed'),
(10, 14, '2023-12-13', '2023-12-15', 50*3, 'confirmed'),
(11, 15, '2023-12-16', '2023-12-18', 28*3, 'pending'),
(12, 16, '2023-12-19', '2023-12-21', 90*3, 'completed'),
(13, 17, '2023-12-22', '2023-12-24', 60*3, 'confirmed'),
(14, 18, '2023-12-25', '2023-12-27', 27*3, 'completed'),
(15, 19, '2023-12-28', '2023-12-30', 95*3, 'confirmed'),
(16, 2, '2024-01-01', '2024-01-03', 55*3, 'completed'),
(17, 2, '2024-01-05', '2024-01-07', 55\*3, 'confirmed');

SELECT

- FROM
  bookings
  -- Query 1: JOIN
  SELECT
  b.booking_id,
  u.name AS customer_name,
  v.vehicle_name,
  b.start_date,
  b.end_date,
  b.booking_status AS status
  FROM
  bookings AS b
  INNER JOIN users AS u ON b.user_id = u.user_id
  INNER JOIN vehicles AS v ON b.vehicle_id = v.vehicle_id
  ORDER BY
  b.booking_id;

-- Query 2: EXISTS
SELECT
v.vehicle_id,
v.vehicle_name AS name,
v.type,
v.model,
v.registration_number,
v.rental_price_per_day AS rental_price,
v.availability_status AS status
FROM
vehicles AS v
WHERE
NOT EXISTS (
SELECT
1
FROM
bookings AS b
WHERE
b.vehicle_id = v.vehicle_id
)
ORDER BY
v.vehicle_id;

-- Query 3: WHERE
SELECT
vehicle_id,
vehicle_name AS name,
type,
model,
registration_number,
rental_price_per_day AS rental_price,
availability_status AS status
FROM
vehicles
WHERE
type = 'car'
AND availability_status = 'available'
ORDER BY
vehicle_id;

-- Query 4: GROUP BY and HAVING
SELECT
v.vehicle_name,
COUNT(b.booking_id) AS total_bookings
FROM
vehicles AS v
JOIN bookings AS b ON v.vehicle_id = b.vehicle_id
GROUP BY
v.vehicle_name
HAVING
COUNT(b.booking_id) > 2
ORDER BY
total_bookings DESC;
