# smartcity.1<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Smart City Management Portal</title>
<style>
    /* --- Global Reset --- */
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
        font-family: "Poppins", sans-serif;
    }

    body {
        background-color: #f5f7fb;
        color: #191717;
        line-height: 1.5;
    }

    /* --- Header --- */
    header {
        background: linear-gradient(90deg, #0a2e73, #1348b5);
        color: white;
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 1rem 3rem;
        box-shadow:0 2px 10px rgba(243, 241, 241, 0.15);
    }

    header h1 {
        font-size: 1.6rem;
        letter-spacing: 1px;
    }

    nav ul {
        list-style: none;
        display: flex;
        gap: 2rem;
    }

    nav a {
        color: white;
        text-decoration: none;
        font-weight: 500;
        transition: color 0.3s;
    }

    nav a:hover {
        color: #9fc8ff;
    }

    /* --- Hero Section --- */
    .hero {
        background: url('https://images.unsplash.com/photo-1504384308090-c894fdcc538d?auto=format&fit=crop&w=2000&q=80') center/cover no-repeat;
        height: 65vh;
        display: flex;
        justify-content: center;
        align-items: center;
        color: white;
        text-align: center;
        position: relative;
    }

    .hero::after {
        content: "";
        position: absolute;
        top: 0; left: 0; right: 0; bottom: 0;
        background: rgba(10, 46, 115, 0.6);
    }

    .hero-content {
        position: relative;
        z-index: 2;
        max-width: 700px;
    }

    .hero-content h2 {
        font-size: 2.5rem;
        margin-bottom: 1rem;
    }

    .hero-content p {
        font-size: 1.1rem;
        opacity: 0.9;
    }

    /* --- Main Dashboard Section --- */
    .dashboard {
        padding: 3rem 5%;
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
        gap: 2rem;
    }

    .card {
        background: white;
        padding: 2rem;
        border-radius: 10px;
        box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
        transition: transform 0.3s, box-shadow 0.3s;
    }

    .card:hover {
        transform: translateY(-5px);
        box-shadow:0 8px 18px rgba(0, 0, 0, 0.15);
    }

    .card h3 {
        color: #0a2e73;
        margin-bottom: 0.5rem;
    }

    .card p {
        font-size: 0.95rem;
        color: #555;
    }

    /* --- Footer --- */
    footer {
        background: #0a2e73;
        color: #cbd6ff;
        text-align: center;
        padding: 1.2rem;
        font-size: 0.9rem;
    }

    footer a {
        color: #9fc8ff;
        text-decoration: none;
        margin-left: 5px;
    }

    @media (max-width: 768px) {
        header {
            flex-direction: column;
            gap: 1rem;
            text-align: center;
        }

        .hero-content h2 {
            font-size: 2rem;
        }

        .dashboard {
            padding: 2rem;
        }
    }
</style>

</head>

<body>
<header>
    <h1 style="color: #f5f7fb;"><span>Smart<span>City Management Portal</h1>
    <nav>
        <ul>
            <li><a href="#">Dashboard</a></li>
            <li><a href="#">Services</a></li>
            <li><a href="#">Cities</a></li>
            <li><a href="#">Settings</a></li>
            <li><a href="#">FAQ</a></li>
        </ul>
    </nav>
</header>

<section class="hero">
    <div class="hero-content">
        <h2 style="color:#f5f7fb">Empowering Cities Through Smart Technology</h2>
        <p style="color: #f5f7fb;">Monitor, analyze, and manage your city’s infrastructure, traffic, energy, and services — all in one unified platform.</p>
    </div>
</section>

<main class="dashboard">
    <div class="card">
        <h3>Traffic Management</h3>
        <p>Real-time traffic monitoring, congestion alerts, and AI-based flow optimization.</p>
    </div>
    <div class="card">
        <h3>Energy Efficiency</h3>
        <p>Track energy usage, optimize grids, and manage renewable sources effectively.</p>
    </div>
    <div class="card">
        <h3>Public Safety</h3>
        <p>Integrate surveillance, emergency response, and citizen alert systems seamlessly.</p>
    </div>
    <div class="card">
        <h3>Waste & Environment</h3>
        <p>Monitor waste collection routes, pollution levels, and sustainability metrics.</p>
    </div>
</main>
  <style>


body::before {
  content: "";
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: url("smartcity1.jpg");
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  z-index: -1;
  opacity: 0.1; /* watermark effect */
}
    .overlay {
      background-color: rgba(255, 255, 255, 0.95);
      padding: 60px 20px;
    }
    .container {
      display: flex;
      flex-wrap: wrap;
      max-width: 1200px;
      margin: auto;
      gap: 20px;
    }
    .box {
      flex: 1 1 500px;
      background-color: #ffffff;
      padding: 30px;
      border-radius: 12px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    }
    h1 {
      text-align: center;
      font-size: 40px;
      font-weight: bold;
      color: #2c3e50;
      margin-bottom: 30px;
    }
    h2 {
      font-size: 28px;
      color: #2c3e50;
      margin-bottom: 20px;
    }
    p, li {
      color: #34495e;
      font-size: 18px;
      line-height: 1.6;
    }
    ul {
      padding-left: 20px;
    }
    .emoji {
      font-size: 36px;
      margin-right: 10px;
      vertical-align: middle;
    }
  
    .images img {
      width: 300px;
      margin: 10px;
      border-radius: 8px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.2);
    }
  </style>
    <link rel="stylesheet" href="style.css" />
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap" rel="stylesheet">
</head>
<body>
  <div class="overlay">
    <div class="container">
      <!-- Problem Statement -->
      <div class="box">
        <h1><span class="emoji">🧠</span>Problem Statement</h1>
        <p>
          Urban residents often struggle to access accurate, up-to-date information about public services,
          infrastructure, and amenities in their city. Existing systems are fragmented, lack transparency,
          and offer limited user interaction. This leads to inefficiencies in service delivery, poor civic
          engagement, and delayed issue resolution.
        </p>
        <p>
          The goal is to develop a <strong>Smart City Management Application</strong> that centralizes city data,
          empowers administrators to manage and monitor urban infrastructure, and enables citizens to easily
          access information, report issues, and provide feedback—fostering a more connected, responsive,
          and efficient urban ecosystem.
        </p>
      </div>

      <!-- Core Features -->
      <div class="box">
        <h2><span class="emoji">🧩</span>Core Features</h2>
        <h3><span class="emoji">👨‍💼</span>Admin Module</h3>
        <ul>
          <li><strong>Dashboard:</strong> Overview of city metrics (e.g., service uptime, reported issues, infrastructure status).</li>
          <li><strong>City Information Management:</strong>
            <ul>
              <li>Add/edit city zones, landmarks, and neighborhoods.</li>
              <li>Upload maps and zoning data.</li>
            </ul>
          </li>
          <li><strong>Public Services Management:</strong>
            <ul>
              <li>Maintain data on hospitals, schools, police/fire stations, transport, etc.</li>
              <li>Update service availability and contact info.</li>
            </ul>
          </li>
          <li><strong>Infrastructure Monitoring:</strong>
            <ul>
              <li>Track roads, bridges, utilities (water, electricity).</li>
              <li>Integrate IoT feeds (optional) for real-time status.</li>
            </ul>
          </li>
          <li><strong>Issue Resolution Panel:</strong>
            <ul>
              <li>View and respond to user-reported issues.</li>
              <li>Assign tasks to departments and track resolution.</li>
            </ul>
          </li>
        </ul>
      </div>
    </div>

    
  </div>
</body>
</html>

<style>
  


    /* ===== Main Dashboard ===== */
    .main-content {
        margin-left: 100px;
        width: calc(100% - 250px);
        padding: 2rem 3rem;
    }

    header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 2rem;
    }

    header h1 {
        color: #0a2e73;
        font-size: 1.8rem;
    }

    .user-profile {
        display: flex;
        align-items: center;
        gap: 10px;
    }

    .user-profile img {
        width: 40px;
        height: 40px;
        border-radius: 50%;
        object-fit: cover;
    }

    /* ===== Info Cards ===== */
    .cards {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
        gap: 1.5rem;
        margin-bottom: 2.5rem;
    }

    .card {
        background: white;
        border-radius: 10px;
        padding: 1.5rem;
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
        transition: transform 0.3s ease, box-shadow 0.3s ease;
    }

    .card:hover {
        transform: translateY(-5px);
        box-shadow: 0 8px 18px rgba(0, 0, 0, 0.1);
    }

    .card h3 {
        font-size: 1rem;
        color: #555;
    }

    .card h2 {
        font-size: 2rem;
        margin: 0.5rem 0;
        color: #0a2e73;
    }

    .card small {
        color: #777;
    }

    /* ===== Data Panels ===== */
    .data-panels {
        display: grid;
        grid-template-columns: 2fr 1fr;
        gap: 2rem;
    }

    .panel {
        background: white;
        border-radius: 10px;
        padding: 1.5rem;
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
    }

    .panel h3 {
        color: #0a2e73;
        margin-bottom: 1rem;
        border-bottom: 2px solid #e6ebf5;
        padding-bottom: 0.5rem;
    }

    .panel table {
        width: 100%;
        border-collapse: collapse;
    }

    .panel table th, .panel table td {
        text-align: left;
        padding: 0.8rem;
        border-bottom: 1px solid #eee;
        font-size: 0.9rem;
    }

    .panel table th {
        color: #555;
    }

    .status {
        font-weight: 600;
        color: #0a2e73;
    }

    .status.alert {
        color: #c62828;
    }

    .status.ok {
        color: #2e7d32;
    }

    @media (max-width: 1024px) {
        .data-panels {
            grid-template-columns: 1fr;
        }

        .main-content {
            padding: 2rem;
        }
    }

    @media (max-width: 768px) {
        .sidebar {
            display: none;
        }

        .main-content {
            margin: 0;
            width: 100%;
        }

        header {
            flex-direction: column;
            align-items: flex-start;
            gap: 1rem;
        }
    }
</style>
</head>
<body>



<!-- ===== Main Dashboard ===== -->
<div class="main-content">
    <header>
        <h1 style="color: #eee;">City Overview Dashboard</h1>
    </header>
    

    <!-- ===== Info Cards ===== -->
    <section class="cards">
        <div class="card">
            <h3>Traffic Flow</h3>
            <h2>82%</h2>
            <small>Normal operations</small>
        </div>
        <div class="card">
            <h3>Energy Usage</h3>
            <h2>68%</h2>
            <small>Stable grid performance</small>
        </div>
        <div class="card">
            <h3>Public Safety</h3>
            <h2>97%</h2>
            <small>Low incidents reported</small>
        </div>
        <div class="card">
            <h3>Air Quality Index</h3>
            <h2>42</h2>
            <small>Good quality</small>
        </div>
    </section>

    <!-- ===== Data Panels ===== -->
    <section class="data-panels">
        <div class="panel">
            <h3>Traffic Updates</h3>
            <table>
                <thead>
                    <tr>
                        <th>Region</th>
                        <th>Congestion</th>
                        <th>Status</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td>Downtown</td><td>High</td><td class="status alert">Attention</td></tr>
                    <tr><td>Industrial Area</td><td>Moderate</td><td class="status">Normal</td></tr>
                    <tr><td>North Ring</td><td>Low</td><td class="status ok">Clear</td></tr>
                </tbody>
            </table>
        </div>

        <div class="panel">
            <h3>Power Grid Alerts</h3>
            <table>
                <thead>
                    <tr>
                        <th>Zone</th>
                        <th>Load</th>
                        <th>Status</th>
                    </tr>
                </thead>
                <tbody>
                    <tr><td>Zone A</td><td>72%</td><td class="status">Stable</td></tr>
                    <tr><td>Zone B</td><td>95%</td><td class="status alert">Overload</td></tr>
                    <tr><td>Zone C</td><td>64%</td><td class="status ok">Optimal</td></tr>
                </tbody>
            </table>
        </div>
    </section>
</div>

</body>
</html>

<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>City Information Management | Smart City Portal</title>
  <style>
    * {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Poppins', sans-serif;
}

body {
  background-color: #f4f6f9;
  color: #333;
}

.dashboard-container {
  display: flex;
  min-height: 100vh;
}


.menu a:hover, .menu a.active {
  background: rgba(255, 255, 255, 0.2);
}

/* Main Content */
.main-content {
  flex: 1;
  padding: 2rem;
  overflow-y: auto;
}

.topbar h1 {
  font-size: 1.8rem;
  font-weight: 600;
  color: #023e8a;
  margin-bottom: 1.5rem;
}

.forms-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 1.5rem;
}

/* Form Cards */
.form-card {
  background: white;
  padding: 1.5rem;
  border-radius: 12px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.08);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.form-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 4px 14px rgba(0,0,0,0.1);
}

.form-card h2 {
  font-size: 1.2rem;
  color: #0077b6;
  margin-bottom: 1rem;
  border-left: 4px solid #0077b6;
  padding-left: 8px;
}

form label {
  display: block;
  margin-top: 1rem;
  font-weight: 600;
  color: #333;
}

form input, form textarea, form select {
  width: 100%;
  margin-top: 0.4rem;
  padding: 0.6rem;
  border: 1px solid #ccc;
  border-radius: 6px;
  font-size: 0.95rem;
  transition: border 0.3s;
}

form input:focus, form textarea:focus, form select:focus {
  border-color: #0077b6;
  outline: none;
}

form textarea {
  resize: none;
  min-height: 80px;
}

form button {
  margin-top: 1.2rem;
  background: #0077b6;
  color: white;
  border: none;
  padding: 0.7rem 1.5rem;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 600;
  transition: background 0.3s;
}

form button:hover {
  background: #0096c7;
}

/* Responsive */
@media (max-width: 768px) {
  .sidebar {
    display: none;
  }

  .main-content {
    padding: 1rem;
  }
}

  </style>

</head>
<body>
 

    <!-- Main Content -->
    <main class="main-content">
      <header class="topbar">
        <h1 style="color: white;">City Information Management</h1>
      </header>

      <section class="forms-container">
        <!-- City Zone Form -->
        <div class="form-card">
          <h2>Add / Edit City Zone</h2>
          <form>
            <label>Zone Name</label>
            <input type="text" placeholder="e.g. Commercial Zone A">

            <label>Description</label>
            <textarea placeholder="Enter details about this zone"></textarea>

            <label>Boundary Coordinates</label>
            <input type="text" placeholder="e.g. Lat/Long points">

            <button type="submit">Save Zone</button>
          </form>
        </div>

        <!-- Landmark Form -->
        <div class="form-card">
          <h2>Add / Edit Landmark</h2>
          <form>
            <label>Landmark Name</label>
            <input type="text" placeholder="e.g. Central Park">

            <label>Location</label>
            <input type="text" placeholder="Coordinates or Address">

            <label>Category</label>
            <select>
              <option>Historical</option>
              <option>Recreational</option>
              <option>Commercial</option>
              <option>Other</option>
            </select>

            <button type="submit">Save Landmark</button>
          </form>
        </div>

        <!-- Neighborhood Form -->
        <div class="form-card">
          <h2>Add / Edit Neighborhood</h2>
          <form>
            <label>Neighborhood Name</label>
            <input type="text" placeholder="e.g. Downtown District">

            <label>Population</label>
            <input type="number" placeholder="e.g. 15000">

            <label>Description</label>
            <textarea placeholder="Brief overview of this neighborhood"></textarea>

            <button type="submit">Save Neighborhood</button>
          </form>
        </div>

        <!-- Upload Maps / Zoning -->
        <div class="form-card">
          <h2>Upload Maps & Zoning Data</h2>
          <form>
            <label>Upload Map File</label>
            <input type="file" accept=".jpg,.png,.svg,.geojson,.shp">

            <label>Upload Zoning Data</label>
            <input type="file" accept=".csv,.json">

            <button type="submit">Upload Files</button>
          </form>
        </div>
      </section>
    </main>
  </div>
</body>
</html>

<footer>
    © 2025 SmartCity Application Portal. All Rights Reserved. | Designed by <a href="#">Section 8 HTML Coders</a>
</footer>
</body>
</html>
