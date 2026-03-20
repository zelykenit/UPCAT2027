<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>UPCAT Review Tracker</title>
  <style>
    body {
      font-family: Arial;
      background: #F5F5F5;
      margin: 0;
      padding: 20px;
    }

    h1 {
      text-align: center;
      color: #7B1113; /* UP Maroon */
    }

    .container {
      max-width: 800px;
      margin: auto;
    }

    .input-group {
      display: flex;
      gap: 10px;
      margin-bottom: 20px;
    }

    input, select {
      padding: 10px;
      border: 2px solid #7B1113;
      border-radius: 5px;
      flex: 1;
    }

    button {
      background: #7B1113;
      color: white;
      border: none;
      padding: 10px 15px;
      cursor: pointer;
      border-radius: 5px;
    }

    button:hover {
      background: #5a0c0e;
    }

    .subject {
      background: white;
      padding: 15px;
      margin-bottom: 15px;
      border-left: 8px solid #014421; /* UP Green */
      border-radius: 10px;
    }

    .subject h2 {
      color: #014421;
      margin-top: 0;
    }

    .topic {
      display: flex;
      justify-content: space-between;
      padding: 8px;
      border-bottom: 1px solid #ddd;
    }

    .done {
      text-decoration: line-through;
      color: gray;
    }

    .progress {
      margin-top: 10px;
      font-weight: bold;
      color: #7B1113;
    }

    .progress-bar {
      height: 10px;
      background: #ddd;
      border-radius: 5px;
      margin-top: 5px;
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      background: #7B1113;
      width: 0%;
    }
  </style>
</head>
<body>

<div class="container">
  <h1>📚 UPCAT Review Tracker</h1>

  <div class="input-group">
    <input type="text" id="topicInput" placeholder="Enter topic...">
    <select id="subjectSelect">
      <option value="Math">Math</option>
      <option value="Science">Science</option>
      <option value="English">English</option>
      <option value="Filipino">Filipino</option>
    </select>
    <button onclick="addTopic()">Add</button>
  </div>

  <div id="tracker"></div>
</div>

<script>
  const data = {
    Math: [],
    Science: [],
    English: [],
    Filipino: []
  };

  function addTopic() {
    const topic = document.getElementById("topicInput").value;
    const subject = document.getElementById("subjectSelect").value;

    if (topic.trim() === "") return;

    data[subject].push({ name: topic, done: false });
    document.getElementById("topicInput").value = "";
    render();
  }

  function toggleDone(subject, index) {
    data[subject][index].done = !data[subject][index].done;
    render();
  }

  function render() {
    const tracker = document.getElementById("tracker");
    tracker.innerHTML = "";

    for (let subject in data) {
      let topics = data[subject];
      let doneCount = topics.filter(t => t.done).length;
      let percent = topics.length ? (doneCount / topics.length) * 100 : 0;

      let div = document.createElement("div");
      div.className = "subject";

      div.innerHTML = `
        <h2>${subject}</h2>
        ${topics.map((t, i) => `
          <div class="topic">
            <span class="${t.done ? 'done' : ''}" onclick="toggleDone('${subject}', ${i})">
              ${t.name}
            </span>
          </div>
        `).join("")}

        <div class="progress">
          Progress: ${Math.round(percent)}%
          <div class="progress-bar">
            <div class="progress-fill" style="width:${percent}%"></div>
          </div>
        </div>
      `;

      tracker.appendChild(div);
    }
  }

  render();
</script>

</body>
</html>
