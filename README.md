<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CRUD App Example</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; background: #f4f4f4; }
        h1 { text-align: center; }
        table { width: 100%; border-collapse: collapse; margin-top: 20px; }
        table, th, td { border: 1px solid #333; }
        th, td { padding: 10px; text-align: left; }
        input { padding: 5px; margin-right: 10px; }
        button { padding: 5px 10px; }
        .form-container { text-align: center; margin-top: 20px; }
    </style>
</head>
<body>

<h1>Student CRUD App</h1>

<div class="form-container">
    <input type="text" id="name" placeholder="Student Name">
    <input type="number" id="grade" placeholder="Grade">
    <button onclick="addStudent()">Add / Update</button>
</div>

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Grade</th>
            <th>Actions</th>
        </tr>
    </thead>
    <tbody id="studentTable"></tbody>
</table>

<script>
let students = JSON.parse(localStorage.getItem('students')) || [];
let editIndex = -1;

function renderTable() {
    const tbody = document.getElementById('studentTable');
    tbody.innerHTML = '';
    students.forEach((student, index) => {
        const row = document.createElement('tr');
        row.innerHTML = `
            <td>${student.name}</td>
            <td>${student.grade}</td>
            <td>
                <button onclick="editStudent(${index})">Edit</button>
                <button onclick="deleteStudent(${index})">Delete</button>
            </td>
        `;
        tbody.appendChild(row);
    });
}

function addStudent() {
    const name = document.getElementById('name').value.trim();
    const grade = document.getElementById('grade').value.trim();
    if (!name || !grade) {
        alert('Please enter both name and grade.');
        return;
    }
    if (editIndex >= 0) {
        students[editIndex] = { name, grade };
        editIndex = -1;
    } else {
        students.push({ name, grade });
    }
    document.getElementById('name').value = '';
    document.getElementById('grade').value = '';
    localStorage.setItem('students', JSON.stringify(students));
    renderTable();
}

function editStudent(index) {
    editIndex = index;
    document.getElementById('name').value = students[index].name;
    document.getElementById('grade').value = students[index].grade;
}

function deleteStudent(index) {
    if (confirm('Are you sure you want to delete this student?')) {
        students.splice(index, 1);
        localStorage.setItem('students', JSON.stringify(students));
        renderTable();
    }
}

// Initial render
renderTable();
</script>

</body>
</html>
