INSERT INTO categories (name)
 VALUES ('Multimedia');

 MySQL said: Documentation

#1062 - Duplicate entry 'Multimedia' for key 'name'


UPDATE equipment SET quantity = -1
 WHERE  id = 1;

 MySQL said: Documentation

#4025 - CONSTRAINT `equipment.quantity` failed for `lab_loan`.`equipment`

DELETE FROM categories WHERE id = 1;

MySQL said: Documentation

#1451 - Cannot delete or update a parent row: a foreign key constraint fails (`lab_loan`.`equipment`, CONSTRAINT `equipment_ibfk_1` FOREIGN KEY (`category_id`) REFERENCES `categories` (`id`))