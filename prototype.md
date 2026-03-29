 

1. Folder structure
2. Database schema
3. Frontend (HTML + CSS)
4. Backend (PHP)
5. CRUD operations for **students** as a core example (you can replicate for teachers, classes, etc.)
6. Security best practices (like prepared statements to avoid SQL injection)

Here’s a complete solution:

---

## **1. Folder Structure**

```
school-management-system/
│
├─ index.php                  # Home page / Dashboard
├─ config.php                 # Database connection
├─ style.css                  # Global styles
├─ students/
│   ├─ list.php               # View all students
│   ├─ add.php                # Add student
│   ├─ edit.php               # Edit student
│   └─ delete.php             # Delete student
└─ assets/
    ├─ images/                # Student images or school logos
    └─ js/                    # Optional JS files
```

---

## **2. Database Schema**

```sql
CREATE DATABASE school_db;

USE school_db;

CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    age INT NOT NULL,
    gender ENUM('Male', 'Female', 'Other') NOT NULL,
    grade VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## **3. Config (Database Connection)**

**config.php**

```php
<?php
$host = "localhost";
$dbname = "school_db";
$username = "root";   // Change if needed
$password = "";       // Change if needed

try {
    $pdo = new PDO("mysql:host=$host;dbname=$dbname;charset=utf8", $username, $password);
    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
} catch (PDOException $e) {
    die("Database connection failed: " . $e->getMessage());
}
?>
```

---

## **4. Global CSS (style.css)**

```css
body {
    font-family: Arial, sans-serif;
    background-color: #f9f9f9;
    margin: 0;
    padding: 0;
}

.container {
    width: 90%;
    max-width: 1200px;
    margin: 40px auto;
    background-color: #fff;
    padding: 30px;
    box-shadow: 0px 0px 10px rgba(0,0,0,0.1);
    border-radius: 8px;
}

h1 {
    text-align: center;
    color: #333;
}

table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 20px;
}

table, th, td {
    border: 1px solid #ddd;
}

th, td {
    padding: 12px;
    text-align: left;
}

th {
    background-color: #f4f4f4;
}

a {
    text-decoration: none;
    color: #007bff;
}

a:hover {
    text-decoration: underline;
}

button {
    padding: 8px 15px;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}

button.add {
    background-color: #28a745;
    color: #fff;
}

button.edit {
    background-color: #ffc107;
    color: #fff;
}

button.delete {
    background-color: #dc3545;
    color: #fff;
}
```

---

## **5. Frontend + Backend Pages**

### **index.php (Dashboard / Home)**

```php
<?php
header("Location: students/list.php");
exit;
?>
```

---

### **students/list.php (View All Students)**

```php
<?php
require '../config.php';

$stmt = $pdo->query("SELECT * FROM students ORDER BY created_at DESC");
$students = $stmt->fetchAll(PDO::FETCH_ASSOC);
?>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Students List</title>
    <link rel="stylesheet" href="../style.css">
</head>
<body>
<div class="container">
    <h1>Students List</h1>
    <a href="add.php"><button class="add">Add New Student</button></a>
    <table>
        <tr>
            <th>ID</th>
            <th>Full Name</th>
            <th>Age</th>
            <th>Gender</th>
            <th>Grade</th>
            <th>Email</th>
            <th>Actions</th>
        </tr>
        <?php foreach($students as $student): ?>
        <tr>
            <td><?= $student['id'] ?></td>
            <td><?= htmlspecialchars($student['full_name']) ?></td>
            <td><?= $student['age'] ?></td>
            <td><?= $student['gender'] ?></td>
            <td><?= htmlspecialchars($student['grade']) ?></td>
            <td><?= htmlspecialchars($student['email']) ?></td>
            <td>
                <a href="edit.php?id=<?= $student['id'] ?>"><button class="edit">Edit</button></a>
                <a href="delete.php?id=<?= $student['id'] ?>" onclick="return confirm('Are you sure?')"><button class="delete">Delete</button></a>
            </td>
        </tr>
        <?php endforeach; ?>
    </table>
</div>
</body>
</html>
```

---

### **students/add.php (Add Student)**

```php
<?php
require '../config.php';

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $name = $_POST['full_name'];
    $age = $_POST['age'];
    $gender = $_POST['gender'];
    $grade = $_POST['grade'];
    $email = $_POST['email'];

    $stmt = $pdo->prepare("INSERT INTO students (full_name, age, gender, grade, email) VALUES (?, ?, ?, ?, ?)");
    $stmt->execute([$name, $age, $gender, $grade, $email]);

    header("Location: list.php");
    exit;
}
?>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Add Student</title>
    <link rel="stylesheet" href="../style.css">
</head>
<body>
<div class="container">
    <h1>Add New Student</h1>
    <form method="POST">
        <label>Full Name</label><br>
        <input type="text" name="full_name" required><br><br>

        <label>Age</label><br>
        <input type="number" name="age" required><br><br>

        <label>Gender</label><br>
        <select name="gender" required>
            <option value="">Select</option>
            <option value="Male">Male</option>
            <option value="Female">Female</option>
            <option value="Other">Other</option>
        </select><br><br>

        <label>Grade</label><br>
        <input type="text" name="grade" required><br><br>

        <label>Email</label><br>
        <input type="email" name="email" required><br><br>

        <button type="submit" class="add">Add Student</button>
    </form>
</div>
</body>
</html>
```

---

### **students/edit.php (Edit Student)**

```php
<?php
require '../config.php';

$id = $_GET['id'];
$stmt = $pdo->prepare("SELECT * FROM students WHERE id = ?");
$stmt->execute([$id]);
$student = $stmt->fetch(PDO::FETCH_ASSOC);

if (!$student) {
    die("Student not found");
}

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $name = $_POST['full_name'];
    $age = $_POST['age'];
    $gender = $_POST['gender'];
    $grade = $_POST['grade'];
    $email = $_POST['email'];

    $stmt = $pdo->prepare("UPDATE students SET full_name=?, age=?, gender=?, grade=?, email=? WHERE id=?");
    $stmt->execute([$name, $age, $gender, $grade, $email, $id]);

    header("Location: list.php");
    exit;
}
?>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Edit Student</title>
    <link rel="stylesheet" href="../style.css">
</head>
<body>
<div class="container">
    <h1>Edit Student</h1>
    <form method="POST">
        <label>Full Name</label><br>
        <input type="text" name="full_name" value="<?= htmlspecialchars($student['full_name']) ?>" required><br><br>

        <label>Age</label><br>
        <input type="number" name="age" value="<?= $student['age'] ?>" required><br><br>

        <label>Gender</label><br>
        <select name="gender" required>
            <option value="Male" <?= $student['gender']=='Male'?'selected':'' ?>>Male</option>
            <option value="Female" <?= $student['gender']=='Female'?'selected':'' ?>>Female</option>
            <option value="Other" <?= $student['gender']=='Other'?'selected':'' ?>>Other</option>
        </select><br><br>

        <label>Grade</label><br>
        <input type="text" name="grade" value="<?= htmlspecialchars($student['grade']) ?>" required><br><br>

        <label>Email</label><br>
        <input type="email" name="email" value="<?= htmlspecialchars($student['email']) ?>" required><br><br>

        <button type="submit" class="edit">Update Student</button>
    </form>
</div>
</body>
</html>
```

---

### **students/delete.php (Delete Student)**

```php
<?php
require '../config.php';

$id = $_GET['id'];

$stmt = $pdo->prepare("DELETE FROM students WHERE id = ?");
$stmt->execute([$id]);

header("Location: list.php");
exit;
?>
```

 
