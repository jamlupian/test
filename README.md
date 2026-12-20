<?php
require_once 'connector.php';
?>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>lupian</title>
</head>
<style>
    table {
        border: 1px solid;
    }
    th {
        border: 1px solid;
    }
    tr {
        border: 1px solid;
    }
</style>
<body>
    <a href='/lupian/create.php' role = "button">Create Student</a>
    <table>
        <tr>
            <th>Student Id</th>
            <th>Student FirstName</th>
            <th>Student LastName</th>
            <th>Student Course</th>
            <th>Student Year</th>
            <th>Student Email</th>
        </tr>

    <tbody>

<?php
    $result = $db->query('SELECT id,fname,lname,course,year,email FROM studentinfo');

    if(!$result){
        die ('Failed'. $db->error);
    } while ($row = $result->fetch_assoc()):
?>

            <tr>
                <td><?=htmlspecialchars ($row['id'], ENT_QUOTES)?></td>
                <td><?=htmlspecialchars ($row['fname'], ENT_QUOTES)?></td>
                <td><?=htmlspecialchars ($row['lname'], ENT_QUOTES)?></td>
                <td><?=htmlspecialchars ($row['course'], ENT_QUOTES)?></td>
                <td><?=htmlspecialchars ($row['year'], ENT_QUOTES)?></td>
                <td><?=htmlspecialchars ($row['email'], ENT_QUOTES)?></td>
                <td>                   
                    <a href="/lupian/edit.php?id=<?= urlencode($row['id']) ?>">Edit</a>
                    <a href="/lupian/delete.php?id=<?= urlencode($row['id']) ?>">Delete</a>
                    <a href = '/lupian/assign.php'>Assign Book</a>
                </td>              
            </tr>

    </tbody>
    <?php endwhile; ?>
    </table>
</body>
</html>

//

<?php
require_once 'connector.php';

$id ='';
$fname ='';
$lname ='';
$course ='';
$year ='';
$email ='';
$errorMessage = '';
$successMessage = '';


if($_SERVER['REQUEST_METHOD'] === 'POST'){
    $id = trim($_POST['id'] ?? '');
    $fname = trim($_POST['fname'] ?? '');
    $lname = trim($_POST['lname'] ?? '');
    $course = trim($_POST['course'] ?? '');
    $year = trim($_POST['year'] ?? '');
    $email = trim($_POST['email'] ?? '');

    if ($id === '' || $fname === '' || $lname === '' || $course === '' || $year === '' || $email === '') {
        $errorMessage = 'Please fill in all fields.';
    } else {
        $sql = 'INSERT INTO studentinfo (id, fname, lname, course, year, email)
                VALUES (?, ?, ?, ?, ?, ?)';
        $stmt = $db->prepare($sql);

         if (!$stmt) {
            $errorMessage = 'Database error: ' . $db->error;
        } else {
            $stmt->bind_param('ssssss', $id, $fname, $lname, $course, $year, $email);

            if ($stmt->execute()) {
                $successMessage = 'Successfully created student.';
                $id = '';
                $fname ='';
                $lname ='';
                $course ='';
                $year ='';
                $email ='';
            } else {
                $errorMessage = 'Could not create student: ' . $stmt->error;
            }

            $stmt->close();
        }
    }
}
?>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Create Student</title>
<style>
        .container {
            border: 1px solid black;
        }
</style>
</head>
<body>
    <div class="container">
        <h2>New Student</h2>

        <?php if ($errorMessage !== ''): ?>
            <p><?= htmlspecialchars($errorMessage, ENT_QUOTES, 'UTF-8') ?></p>
        <?php endif; ?>

        <?php if ($successMessage !== ''): ?>
            <p><?= htmlspecialchars($successMessage, ENT_QUOTES, 'UTF-8') ?></p>
        <?php endif; ?>

        <form method="post">
            <label>Student ID</label>
            <input id="id" name ="id" type="text" value="<?= htmlspecialchars($id) ?>" required>

            <label>Student First Name</label>
            <input id="fname" name ="fname" type="text" value="<?= htmlspecialchars($fname) ?>" required>

            <label>Student Last Name</label>
            <input id="lname" name ="lname" type="text" value="<?= htmlspecialchars($lname) ?>" required>

            <label>Student Course</label>
            <input id="course" name ="course" type="text" value="<?= htmlspecialchars($course) ?>" required>

            <label>Student Year</label>
            <input id="year" name ="year" type="text" value="<?= htmlspecialchars($year) ?>" required>

            <label>Student Email</label>
            <input id="email" name ="email" type="text" value="<?= htmlspecialchars($email) ?>" required>



            <button type="submit">Save Student</button>
            <a href="index.php">Cancel</a>
        </form>

    </div>
</body>
</html>

//

<?php
require_once 'connector.php';

$id = trim($_GET['id'] ?? $_POST['id'] ?? '');
$fname = '';
$lname = '';
$course = '';
$year = '';
$email = '';
$message = '';

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $fname = trim($_POST['fname'] ?? '');
    $lname = trim($_POST['lname'] ?? '');
    $course = trim($_POST['course'] ?? '');
    $year = trim($_POST['year'] ?? '');
    $email = trim($_POST['email'] ?? '');

    if ($id === '' || $fname === '' || $lname === '' || $course === '' || $year === '' || $email === '') {
        $message = 'Please fill in all fields.';
    } else {
        $stmt = $db->prepare(
            'UPDATE studentinfo SET fname = ?, lname = ?, course = ?, year = ?, email = ? WHERE id = ?'
        );

        if (!$stmt) {
            $message = 'Database error: ' . $db->error;
        } else {
            $stmt->bind_param('ssssss', $fname, $lname, $course, $year, $email, $id);

            if ($stmt->execute()) {
                header('Location: index.php');
                exit;
            }

            $message = 'Could not update student: ' . $stmt->error;
            $stmt->close();
        }
    }
} elseif ($id !== '') {
    $stmt = $db->prepare(
        'SELECT fname, lname, course, year, email FROM studentinfo WHERE id = ?'
    );

    if ($stmt) {
        $stmt->bind_param('s', $id);
        $stmt->execute();
        $result = $stmt->get_result();
        $student = $result->fetch_assoc();

        if ($student) {
            $fname = $student['fname'];
            $lname = $student['lname'];
            $course = $student['course'];
            $year = $student['year'];
            $email = $student['email'];
        } else {
            $message = 'Student not found.';
        }

        $stmt->close();
    } else {
        $message = 'Database error: ' . $db->error;
    }
} else {
    $message = 'Student ID is required.';
}
?>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Edit Student</title>
</head>
<body>
    <h2>Edit Student</h2>

    <?php if ($message !== ''): ?>
        <p><?= htmlspecialchars($message, ENT_QUOTES, 'UTF-8') ?></p>
    <?php endif; ?>

    <form method="post">
        <input type="hidden" name="id" value="<?= htmlspecialchars($id, ENT_QUOTES, 'UTF-8') ?>">

        <label>Student ID</label>
        <input type="text" value="<?= htmlspecialchars($id, ENT_QUOTES, 'UTF-8') ?>" disabled>

        <label>Student First Name</label>
        <input name="fname" type="text" value="<?= htmlspecialchars($fname, ENT_QUOTES, 'UTF-8') ?>" required>

        <label>Student Last Name</label>
        <input name="lname" type="text" value="<?= htmlspecialchars($lname, ENT_QUOTES, 'UTF-8') ?>" required>

        <label>Student Course</label>
        <input name="course" type="text" value="<?= htmlspecialchars($course, ENT_QUOTES, 'UTF-8') ?>" required>

        <label>Student Year</label>
        <input name="year" type="text" value="<?= htmlspecialchars($year, ENT_QUOTES, 'UTF-8') ?>" required>

        <label>Student Email</label>
        <input name="email" type="email" value="<?= htmlspecialchars($email, ENT_QUOTES, 'UTF-8') ?>" required>

        <button type="submit">Update Student</button>
        <a href="index.php">Cancel</a>
    </form>
</body>
</html>

//

<?php
require_once 'connector.php';

$message = '';

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $id = trim($_POST['id'] ?? '');

    if ($id === '') {
        $message = 'Student ID is required.';
    } else {
        $stmt = $db->prepare('DELETE FROM studentinfo WHERE id = ?');

        if (!$stmt) {
            $message = 'Database error: ' . $db->error;
        } else {
            $stmt->bind_param('s', $id);

            if ($stmt->execute()) {
                header('Location: index.php');
                exit;
            }

            $message = 'Could not delete student: ' . $stmt->error;
            $stmt->close();
        }
    }
} else {
    $id = trim($_GET['id'] ?? '');
}
?>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Delete Student</title>
</head>
<body>
    <h2>Delete Student</h2>

    <?php if ($message !== ''): ?>
        <p><?= htmlspecialchars($message, ENT_QUOTES, 'UTF-8') ?></p>
    <?php endif; ?>

    <p>Are you sure you want to delete student ID <?= htmlspecialchars($id, ENT_QUOTES, 'UTF-8') ?>?</p>

    <form method="post">
        <input type="hidden" name="id" value="<?= htmlspecialchars($id, ENT_QUOTES, 'UTF-8') ?>">
        <button type="submit">Delete</button>
        <a href="index.php">Cancel</a>
    </form>
</body>
</html>
