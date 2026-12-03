
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Smart College Van System</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f1f5f9;
  color: #172554;
}

header {
  background: #155eef;
  color: white;
  padding: 22px 15px;
  text-align: center;
}

header h1 {
  font-size: 23px;
  margin: 0 0 7px;
}

header p {
  margin: 0;
  font-size: 13px;
}

.container {
  max-width: 650px;
  margin: 20px auto;
  padding: 15px;
}

.card {
  background: white;
  padding: 20px;
  margin-bottom: 15px;
  border-radius: 14px;
  box-shadow: 0 2px 8px #00000010;
}

h2 {
  font-size: 19px;
  margin-top: 0;
}

button {
  border: none;
  padding: 13px;
  border-radius: 9px;
  cursor: pointer;
  font-size: 15px;
  font-weight: bold;
}

.role-buttons {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
}

.role-buttons button {
  background: #dbeafe;
  color: #155eef;
}

.role-buttons button.active {
  background: #155eef;
  color: white;
}

.action {
  width: 100%;
  color: white;
  margin-top: 10px;
}

.coming {
  background: #16a34a;
}

.not-coming {
  background: #dc2626;
}

.stop {
  background: #e0f2fe;
  padding: 12px;
  border-radius: 8px;
  margin: 8px 0;
}

input, select {
  width: 100%;
  padding: 12px;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  margin: 8px 0 14px;
  font-size: 15px;
}

.status {
  color: #15803d;
  font-weight: bold;
}

.hidden {
  display: none;
}

footer {
  text-align: center;
  padding: 20px;
  color: #64748b;
  font-size: 12px;
}
</style>
</head>

<body>

<header>
  <h1>🚌 Smart College Van</h1>
  <p>College Transportation Management System</p>
</header>

<div class="container">

  <div class="card">
    <h2>Select Your Portal</h2>
    <div class="role-buttons">
      <button class="active" onclick="showPortal('student',this)">Student</button>
      <button onclick="showPortal('driver',this)">Driver</button>
      <button onclick="showPortal('owner',this)">Owner</button>
    </div>
  </div>

  <section id="student" class="portal">

    <div class="card">
      <h2>Student Dashboard</h2>

      <label>Student Name</label>
      <input id="studentName" placeholder="Enter your name">

      <label>Assigned Van</label>
      <select id="studentVan">
        <option>Van 1</option>
        <option>Van 2</option>
        <option>Van 3</option>
      </select>

      <label>Pickup Stop</label>
      <select id="studentStop">
        <option>Gangapur Road</option>
        <option>College Road</option>
        <option>Canada Corner</option>
        <option>CBS</option>
      </select>

      <h2>Today's Pickup</h2>

      <button class="action coming"
        onclick="sendRequest('Coming')">
        I AM COMING
      </button>

      <button class="action not-coming"
        onclick="sendRequest('Not Coming')">
        I AM NOT COMING
      </button>

      <p id="requestStatus">No request submitted.</p>
    </div>

    <div class="card">
      <h2>Van Tracking</h2>
      <p>Assigned Van: <b id="trackingVan">Van 1</b></p>
      <p>Tracking status: <span id="trackingStatus">Waiting for driver</span></p>
      <p>Live map will be connected in the GPS stage.</p>
    </div>

  </section>

  <section id="driver" class="portal hidden">

    <div class="card">
      <h2>Driver Dashboard</h2>

      <label>Select Van</label>
      <select id="driverVan">
        <option>Van 1</option>
        <option>Van 2</option>
        <option>Van 3</option>
      </select>

      <button class="action coming" onclick="startTrip()">
        START TRIP
      </button>

      <button class="action not-coming" onclick="stopTrip()">
        STOP TRIP
      </button>

      <p id="driverStatus">Trip not started.</p>
    </div>

    <div class="card">
      <h2>Today's Pickup List</h2>
      <div id="pickupList">
        <p>No live requests yet.</p>
      </div>
    </div>

  </section>

  <section id="owner" class="portal hidden">

    <div class="card">
      <h2>Van Owner Dashboard</h2>
      <p>Total Vans: <b>3</b></p>
      <p>Van 1: <span id="van1Status">Not started</span></p>
      <p>Van 2: Not started</p>
      <p>Van 3: Not started</p>
      <p>Live location monitoring will be connected later.</p>
    </div>

  </section>

</div>

<footer>
  Smart College Van System | Project Prototype
</footer>

<script>
let requests = [];

function showPortal(name, button) {
  document.querySelectorAll('.portal').forEach(portal => {
    portal.classList.add('hidden');
  });

  document.getElementById(name).classList.remove('hidden');

  document.querySelectorAll('.role-buttons button')
    .forEach(btn => btn.classList.remove('active'));

  button.classList.add('active');
}

function sendRequest(status) {
  const name = document.getElementById('studentName').value.trim();
  const van = document.getElementById('studentVan').value;
  const stop = document.getElementById('studentStop').value;

  if (!name) {
    alert('Please enter your name');
    return;
  }

  requests = requests.filter(r => r.name !== name);

  requests.push({
    name: name,
    van: van,
    stop: stop,
    status: status
  });

  document.getElementById('requestStatus').innerText =
    'Your request: ' + status;

  document.getElementById('trackingVan').innerText = van;

  updatePickupList();
}

function updatePickupList() {
  const van = document.getElementById('driverVan').value;

  const filtered = requests.filter(r =>
    r.van === van && r.status === 'Coming'
  );

  const list = document.getElementById('pickupList');

  if (filtered.length === 0) {
    list.innerHTML = '<p>No confirmed pickups.</p>';
    return;
  }

  list.innerHTML = filtered.map(r =>
    '<div class="stop"><b>' +
    r.stop + '</b><br>' +
    r.name + '</div>'
  ).join('');
}

document.getElementById('driverVan')
  .addEventListener('change', updatePickupList);

function startTrip() {
  document.getElementById('driverStatus').innerText =
    'Trip started. GPS connection coming next.';

  document.getElementById('van1Status').innerText =
    'Trip started';
  updatePickupList();
}

function stopTrip() {
  document.getElementById('driverStatus').innerText =
    'Trip stopped.';
  document.getElementById('trackingStatus').innerText =
    'Tracking stopped';
  document.getElementById('van1Status').innerText =
    'Not started';
}
</script>

</body>
</html>
