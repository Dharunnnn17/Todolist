# Ex03 To-Do List using JavaScript
## Date: 23.11.2026
## NAME : DHARUN ARULSELVAN
## REG NO : 212224220024

## AIM
To create a To-do Application with all features using JavaScript.

## ALGORITHM
### STEP 1
Build the HTML structure (index.html).

### STEP 2
Style the App (style.css).

### STEP 3
Plan the features the To-Do App should have.

### STEP 4
Create a To-do application using Javascript.

### STEP 5
Add functionalities.

### STEP 6
Test the App.

### STEP 7
Open the HTML file in a browser to check layout and functionality.

### STEP 8
Fix styling issues and refine content placement.

### STEP 9
Deploy the website.

### STEP 10
Upload to GitHub Pages for free hosting.

## PROGRAM
### index.html:
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My To-Do List</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="container">

        <h1>My To-Do List</h1>
        <p>Organize your day, one task at a time!</p>

        <div class="input-section">
            <input type="text" id="taskInput" placeholder="Enter your task">
            <button onclick="addTask()">Add Task</button>
        </div>

        <div class="stats">
            <span>Total: <b id="total">0</b></span>
            <span>Completed: <b id="completed">0</b></span>
            <span>Pending: <b id="pending">0</b></span>
        </div>

        <div class="filters">
            <button onclick="filterTasks('all')">All</button>
            <button onclick="filterTasks('completed')">Completed</button>
            <button onclick="filterTasks('pending')">Pending</button>
        </div>

        <ul id="taskList"></ul>

    </div>

    
<script>
    let tasks = [];

    function addTask() {
        let input = document.getElementById("taskInput");
        let taskName = input.value.trim();

        if (taskName === "") {
            alert("Please enter a task!");
            return;
        }

        tasks.push({
            name: taskName,
            completed: false
        });

        input.value = "";
        displayTasks();
    }

    function displayTasks(filter = "all") {
        let taskList = document.getElementById("taskList");
        taskList.innerHTML = "";

        tasks.forEach((task, index) => {
            if (filter === "completed" && !task.completed) return;
            if (filter === "pending" && task.completed) return;

            let li = document.createElement("li");

            let span = document.createElement("span");
            span.textContent = task.name;

            if (task.completed) {
                span.classList.add("completed-task");
            }

            span.onclick = function() {
                task.completed = !task.completed;
                displayTasks(filter);
            };

            let deleteBtn = document.createElement("button");
            deleteBtn.textContent = "Delete";
            deleteBtn.className = "delete-btn";

            deleteBtn.onclick = function() {
                tasks.splice(index, 1);
                displayTasks(filter);
            };

            li.appendChild(span);
            li.appendChild(deleteBtn);
            taskList.appendChild(li);
        });

        let completedCount = tasks.filter(t => t.completed).length;

        document.getElementById("total").textContent = tasks.length;
        document.getElementById("completed").textContent = completedCount;
        document.getElementById("pending").textContent =
            tasks.length - completedCount;
    }

    function filterTasks(type) {
        displayTasks(type);
    }
</script>
</body>
</html>
```
### style.css:
```

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #eeeaff;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
}

.container {
    background: white;
    width: 450px;
    padding: 30px;
    border-radius: 15px;
    box-shadow: 0 5px 20px #0002;
}

h1 {
    color: #5936b4;
    text-align: center;
    margin-bottom: 10px;
}

p {
    text-align: center;
    color: gray;
    margin-bottom: 25px;
}

.input-section {
    display: flex;
    gap: 10px;
}

input {
    flex: 1;
    padding: 12px;
    border: 1px solid #ccc;
    border-radius: 6px;
}

button {
    padding: 10px 15px;
    border: none;
    background: #7045c5;
    color: white;
    border-radius: 6px;
    cursor: pointer;
}

button:hover {
    background: #4e299c;
}

.stats {
    display: flex;
    justify-content: space-between;
    margin: 25px 0;
    font-size: 13px;
    color: #555;
}

.filters {
    display: flex;
    justify-content: center;
    gap: 10px;
    margin-bottom: 20px;
}

li {
    list-style: none;
    background: #f4f0ff;
    padding: 12px;
    margin-bottom: 10px;
    border-radius: 6px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.completed-task {
    text-decoration: line-through;
    color: gray;
}

.delete-btn {
    background: #e74c3c;
}

```
## OUTPUT
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/a0334b73-63fb-407a-a728-ec94ffe3b28d" />


## RESULT
The program for creating To-do list using JavaScript is executed successfully.
