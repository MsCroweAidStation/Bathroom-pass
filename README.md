# Bathroom-pass
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Bathroom & Hall Pass System</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body {
    font-family: Arial, sans-serif;
    background: #f4f6f8;
    padding: 20px;
    max-width: 1000px;
    margin: auto;
}
h1, h2 {
    text-align: center;
}
input, select, button {
    padding: 10px;
    margin: 5px;
    font-size: 15px;
}
button {
    cursor: pointer;
}
table {
    width: 100%;
    border-collapse: collapse;
    background: white;
    margin-top: 15px;
}
th, td {
    border: 1px solid #ccc;
    padding: 8px;
    text-align: center;
}
th {
    background: #e8eaed;
}
.active {
    background: #fff3cd;
}
.alert {
    background: #f8d7da;
}
.controls {
    text-align: center;
}
</style>
</head>

<body>

<h1>🚻 Bathroom & Hall Pass System</h1>

<div class="controls">
    <input id="teacherPin" type="password" placeholder="Teacher PIN">
    <select id="passType">
        <option>Bathroom</option>
        <option>Hall</option>
    </select>
    <select id="period">
        <option>Period 1</option>
        <option>Period 2</option>
        <option>Period 3</option>
        <option>Period 4</option>
        <option>Period 5</option>
        <option>Period 6</option>
        <option>Period 7</option>
    </select>
    <br>
    <input id="studentId" placeholder="Scan Student ID">
    <input id="studentName" placeholder="Student Name">
    <br>
    <button onclick="checkOut()">Check Out</button>
    <button onclick="checkIn()">Check In</button>
    <button onclick="exportCSV()">Export CSV</button>
</div>

<h2>Active Pass</h2>
<table id="activeTable">
<tr>
<th>ID</th>
<th>Name</th>
<th>Pass Type</th>
<th>Period</th>
<th>Time Out</th>
<th>Minutes</th>
</tr>
</table>

<h2>Pass History</h2>
<table id="historyTable">
<tr>
<th>Date</th>
<th>ID</th>
<th>Name</th>
<th>Type</th>
<th>Period</th>
<th>Out</th>
<th>In</th>
<th>Minutes</th>
</tr>
</table>

<script>
const TEACHER_PIN = "1234";        // CHANGE THIS
const MAX_MINUTES = 10;           // CHANGE TIME LIMIT
const ONE_OUT_ONLY = true;        // TOGGLE RULE

let active = JSON.parse(localStorage.getItem("active")) || null;
let history = JSON.parse(localStorage.getItem("history")) || [];

function save() {
    localStorage.setItem("active", JSON.stringify(active));
    localStorage.setItem("history", JSON.stringify(history));
}

function checkPin() {
    if (teacherPin.value !== TEACHER_PIN) {
        alert("Incorrect Teacher PIN");
        return false;
    }
    return true;
}

function checkOut() {
    if (!checkPin()) return;

    if (ONE_OUT_ONLY && active) {
        alert("Only one student out at a time.");
        return;
    }

    const id = studentId.value.trim();
    const name = studentName.value.trim();
    if (!id || !name) return alert("Enter ID and Name");

    active = {
        id,
        name,
        type: passType.value,
        period: period.value,
        out: new Date().toISOString()
    };

    studentId.value = "";
    studentName.value = "";
    save();
    render();
}

function checkIn() {
    if (!checkPin()) return;
    if (!active) return alert("No student currently out");

    const inTime = new Date();
    const outTime = new Date(active.out);
    const minutes = Math.round((inTime - outTime) / 60000);

    history.unshift({
        date: outTime.toLocaleDateString(),
        ...active,
        in: inTime.toLocaleTimeString(),
        minutes
    });

    active = null;
    save();
    render();
}

function render() {
    const activeTable = document.getElementById("activeTable");
    activeTable.innerHTML = `
    <tr>
    <th>ID</th><th>Name</th><th>Pass Type</th>
    <th>Period</th><th>Time Out</th><th>Minutes</th>
    </tr>`;

    if (active) {
        const mins = Math.round((Date.now() - new Date(active.out)) / 60000);
        const alertClass = mins >= MAX_MINUTES ? "alert" : "active";

        activeTable.innerHTML += `
        <tr class="${alertClass}">
        <td>${active.id}</td>
        <td>${active.name}</td>
        <td>${active.type}</td>
        <td>${active.period}</td>
        <td>${new Date(active.out).toLocaleTimeString()}</td>
        <td>${mins}</td>
        </tr>`;
    }

    const historyTable = document.getElementById("historyTable");
    historyTable.innerHTML = `
    <tr>
    <th>Date</th><th>ID</th><th>Name</th>
    <th>Type</th><th>Period</th>
    <th>Out</th><th>In</th><th>Minutes</th>
    </tr>`;

    history.forEach(h => {
        historyTable.innerHTML += `
        <tr>
        <td>${h.date}</td>
        <td>${h.id}</td>
        <td>${h.name}</td>
        <td>${h.type}</td>
        <td>${h.period}</td>
        <td>${new Date(h.out).toLocaleTimeString()}</td>
        <td>${h.in}</td>
        <td>${h.minutes}</td>
        </tr>`;
    });
}

function exportCSV() {
    let csv = "Date,ID,Name,Type,Period,Out,In,Minutes\n";
    history.forEach(h => {
        csv += `${h.date},${h.id},${h.name},${h.type},${h.period},${new Date(h.out).toLocaleTimeString()},${h.in},${h.minutes}\n`;
    });

    const blob = new Blob([csv], { type: "text/csv" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = "bathroom_pass_log.csv";
    a.click();
}

setInterval(render, 60000);
render();
</script>

</body>
</html>
