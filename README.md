# codeAlpha_Fitness-tracking-app
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FitTrack - Fitness Tracker</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --primary: #4361ee;
            --secondary: #3a0ca3;
            --accent: #4cc9f0;
            --success: #4ade80;
            --warning: #f59e0b;
            --danger: #ef4444;
            --light: #f8f9fa;
            --dark: #212529;
            --gray: #6c757d;
        }

        body {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: var(--dark);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px;
            background-color: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            margin-bottom: 30px;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .logo i {
            font-size: 2.5rem;
            color: var(--primary);
        }

        .logo h1 {
            font-size: 1.8rem;
            color: var(--secondary);
        }

        .user-profile {
            display: flex;
            align-items: center;
            gap: 10px;
            background: var(--light);
            padding: 10px 20px;
            border-radius: 50px;
            cursor: pointer;
        }

        .user-profile img {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            object-fit: cover;
        }

        .tabs {
            display: flex;
            background-color: rgba(255, 255, 255, 0.95);
            border-radius: 15px;
            padding: 10px;
            margin-bottom: 20px;
            overflow-x: auto;
        }

        .tab {
            padding: 12px 25px;
            border-radius: 10px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s ease;
            white-space: nowrap;
        }

        .tab.active {
            background-color: var(--primary);
            color: white;
        }

        .tab-content {
            display: none;
        }

        .tab-content.active {
            display: block;
        }

        .dashboard {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .card {
            background-color: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            padding: 25px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s ease;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .card-title {
            font-size: 1.3rem;
            color: var(--secondary);
        }

        .card-icon {
            width: 50px;
            height: 50px;
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
        }

        .bg-primary {
            background-color: var(--primary);
            color: white;
        }

        .bg-success {
            background-color: var(--success);
            color: white;
        }

        .bg-warning {
            background-color: var(--warning);
            color: white;
        }

        .bg-accent {
            background-color: var(--accent);
            color: white;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
        }

        .stat-item {
            text-align: center;
            padding: 15px;
            border-radius: 15px;
            background-color: var(--light);
        }

        .stat-value {
            font-size: 1.8rem;
            font-weight: bold;
            color: var(--primary);
        }

        .stat-label {
            font-size: 0.9rem;
            color: var(--gray);
            margin-top: 5px;
        }

        .progress-bar {
            height: 10px;
            background-color: #e9ecef;
            border-radius: 5px;
            margin: 15px 0;
            overflow: hidden;
        }

        .progress {
            height: 100%;
            border-radius: 5px;
        }

        .progress-steps {
            background-color: var(--success);
        }

        .progress-calories {
            background-color: var(--warning);
        }

        .progress-workout {
            background-color: var(--accent);
        }

        .workout-list {
            list-style: none;
        }

        .workout-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
            border-bottom: 1px solid #e9ecef;
        }

        .workout-item:last-child {
            border-bottom: none;
        }

        .workout-info {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .workout-icon {
            width: 40px;
            height: 40px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
        }

        .workout-details h4 {
            font-size: 1.1rem;
            margin-bottom: 5px;
        }

        .workout-details p {
            font-size: 0.9rem;
            color: var(--gray);
        }

        .workout-actions {
            display: flex;
            gap: 10px;
        }

        .btn {
            padding: 10px 20px;
            border: none;
            border-radius: 10px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .btn-primary {
            background-color: var(--primary);
            color: white;
        }

        .btn-success {
            background-color: var(--success);
            color: white;
        }

        .btn-danger {
            background-color: var(--danger);
            color: white;
        }

        .btn-outline {
            background-color: transparent;
            border: 1px solid var(--primary);
            color: var(--primary);
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: var(--secondary);
        }

        .form-control {
            width: 100%;
            padding: 15px;
            border: 1px solid #e9ecef;
            border-radius: 10px;
            font-size: 1rem;
            transition: border 0.3s ease;
        }

        .form-control:focus {
            outline: none;
            border-color: var(--primary);
        }

        .goal-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px;
            background-color: var(--light);
            border-radius: 10px;
            margin-bottom: 15px;
        }

        .goal-info h4 {
            margin-bottom: 5px;
        }

        .goal-info p {
            font-size: 0.9rem;
            color: var(--gray);
        }

        .goal-progress {
            width: 60px;
            height: 60px;
            position: relative;
        }

        .progress-circle {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            background: conic-gradient(var(--success) 0% 75%, #e9ecef 75% 100%);
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .progress-circle::before {
            content: "75%";
            position: absolute;
            width: 50px;
            height: 50px;
            background-color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
        }

        .chart-container {
            height: 250px;
            margin-top: 20px;
        }

        .history-list {
            list-style: none;
        }

        .history-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px;
            background-color: var(--light);
            border-radius: 10px;
            margin-bottom: 15px;
        }

        .history-date {
            font-weight: bold;
            color: var(--secondary);
        }

        .history-stats {
            display: flex;
            gap: 15px;
        }

        .history-stat {
            text-align: center;
        }

        .history-value {
            font-weight: bold;
            color: var(--primary);
        }

        .history-label {
            font-size: 0.8rem;
            color: var(--gray);
        }

        @media (max-width: 768px) {
            header {
                flex-direction: column;
                gap: 15px;
                text-align: center;
            }

            .dashboard {
                grid-template-columns: 1fr;
            }

            .stats-grid {
                grid-template-columns: 1fr;
            }

            .history-stats {
                flex-direction: column;
                gap: 5px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <div class="logo">
                <i class="fas fa-dumbbell"></i>
                <h1>FitTrack Pro</h1>
            </div>
            <div class="user-profile">
                <img src="https://ui-avatars.com/api/?name=John+Doe&background=4361ee&color=fff" alt="User">
                <span>Brian ochieng</span>
            </div>
        </header>

        <div class="tabs">
            <div class="tab active" data-tab="dashboard">Dashboard</div>
            <div class="tab" data-tab="log-activity">Log Activity</div>
            <div class="tab" data-tab="history">History</div>
            <div class="tab" data-tab="goals">Goals</div>
        </div>

        <div class="tab-content active" id="dashboard">
            <div class="dashboard">
                <div class="card">
                    <div class="card-header">
                        <h2 class="card-title">Today's Activity</h2>
                        <div class="card-icon bg-primary">
                            <i class="fas fa-walking"></i>
                        </div>
                    </div>
                    <div class="stats-grid">
                        <div class="stat-item">
                            <div class="stat-value" id="today-steps">8,542</div>
                            <div class="stat-label">Steps</div>
                            <div class="progress-bar">
                                <div class="progress progress-steps" id="steps-progress" style="width: 85%"></div>
                            </div>
                            <div class="stat-label" id="steps-goal-text">85% of 10,000 goal</div>
                        </div>
                        <div class="stat-item">
                            <div class="stat-value" id="today-calories">420</div>
                            <div class="stat-label">Calories</div>
                            <div class="progress-bar">
                                <div class="progress progress-calories" id="calories-progress" style="width: 60%"></div>
                            </div>
                            <div class="stat-label" id="calories-goal-text">60% of 700 goal</div>
                        </div>
                        <div class="stat-item">
                            <div class="stat-value" id="today-workout">45</div>
                            <div class="stat-label">Workout (min)</div>
                            <div class="progress-bar">
                                <div class="progress progress-workout" id="workout-progress" style="width: 75%"></div>
                            </div>
                            <div class="stat-label" id="workout-goal-text">75% of 60 min goal</div>
                        </div>
                        <div class="stat-item">
                            <div class="stat-value" id="today-distance">6.2</div>
                            <div class="stat-label">Distance (km)</div>
                            <div class="progress-bar">
                                <div class="progress progress-steps" id="distance-progress" style="width: 62%"></div>
                            </div>
                            <div class="stat-label" id="distance-goal-text">62% of 10 km goal</div>
                        </div>
                    </div>
                </div>

                <div class="card">
                    <div class="card-header">
                        <h2 class="card-title">Weekly Progress</h2>
                        <div class="card-icon bg-accent">
                            <i class="fas fa-chart-line"></i>
                        </div>
                    </div>
                    <div class="chart-container">
                        <canvas id="weeklyChart"></canvas>
                    </div>
                </div>

                <div class="card">
                    <div class="card-header">
                        <h2 class="card-title">Recent Activities</h2>
                        <div class="card-icon bg-success">
                            <i class="fas fa-running"></i>
                        </div>
                    </div>
                    <ul class="workout-list" id="recent-activities">
                        <!-- Activities will be populated by JavaScript -->
                    </ul>
                    <button class="btn btn-primary" style="width: 100%; margin-top: 15px;" id="add-activity-btn">
                        <i class="fas fa-plus"></i> Add New Activity
                    </button>
                </div>

                <div class="card">
                    <div class="card-header">
                        <h2 class="card-title">Goals Progress</h2>
                        <div class="card-icon bg-warning">
                            <i class="fas fa-bullseye"></i>
                        </div>
                    </div>
                    <div class="goal-item">
                        <div class="goal-info">
                            <h4>Daily Steps</h4>
                            <p>Target: 10,000 • Current: 8,542</p>
                            <div class="progress-bar">
                                <div class="progress progress-steps" style="width: 85%"></div>
                            </div>
                        </div>
                        <div class="goal-progress">
                            <div class="progress-circle"></div>
                        </div>
                    </div>
                    <div class="goal-item">
                        <div class="goal-info">
                            <h4>Weekly Workouts</h4>
                            <p>Target: 5 sessions • Current: 3 sessions</p>
                            <div class="progress-bar">
                                <div class="progress progress-calories" style="width: 60%"></div>
                            </div>
                        </div>
                        <div class="goal-progress">
                            <div class="progress-circle"></div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <div class="tab-content" id="log-activity">
            <div class="card">
                <div class="card-header">
                    <h2 class="card-title">Log New Activity</h2>
                </div>
                <form id="activity-form">
                    <div class="form-group">
                        <label for="activity-type">Activity Type</label>
                        <select class="form-control" id="activity-type" required>
                            <option value="">Select activity type</option>
                            <option value="walking">Walking</option>
                            <option value="running">Running</option>
                            <option value="cycling">Cycling</option>
                            <option value="swimming">Swimming</option>
                            <option value="strength">Strength Training</option>
                            <option value="yoga">Yoga</option>
                            <option value="other">Other</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label for="activity-duration">Duration (minutes)</label>
                        <input type="number" class="form-control" id="activity-duration" placeholder="e.g., 45" required>
                    </div>
                    <div class="form-group">
                        <label for="activity-calories">Calories Burned</label>
                        <input type="number" class="form-control" id="activity-calories" placeholder="e.g., 300" required>
                    </div>
                    <div class="form-group">
                        <label for="activity-steps">Steps (if applicable)</label>
                        <input type="number" class="form-control" id="activity-steps" placeholder="e.g., 5000">
                    </div>
                    <div class="form-group">
                        <label for="activity-distance">Distance (km, if applicable)</label>
                        <input type="number" class="form-control" id="activity-distance" placeholder="e.g., 5.2" step="0.1">
                    </div>
                    <div class="form-group">
                        <label for="activity-date">Date</label>
                        <input type="date" class="form-control" id="activity-date" required>
                    </div>
                    <div class="form-group">
                        <label for="activity-notes">Notes</label>
                        <textarea class="form-control" id="activity-notes" rows="3" placeholder="Any additional notes..."></textarea>
                    </div>
                    <button type="submit" class="btn btn-primary">
                        <i class="fas fa-save"></i> Save Activity
                    </button>
                </form>
            </div>
        </div>

        <div class="tab-content" id="history">
            <div class="card">
                <div class="card-header">
                    <h2 class="card-title">Activity History</h2>
                    <button class="btn btn-outline" id="clear-history-btn">
                        <i class="fas fa-trash"></i> Clear History
                    </button>
                </div>
                <div id="history-container">
                    <ul class="history-list" id="activity-history">
                        <!-- History will be populated by JavaScript -->
                    </ul>
                </div>
            </div>
        </div>

        <div class="tab-content" id="goals">
            <div class="card">
                <div class="card-header">
                    <h2 class="card-title">Set Fitness Goals</h2>
                </div>
                <form id="goals-form">
                    <div class="form-group">
                        <label for="daily-steps-goal">Daily Steps Goal</label>
                        <input type="number" class="form-control" id="daily-steps-goal" placeholder="e.g., 10000" value="10000">
                    </div>
                    <div class="form-group">
                        <label for="daily-calories-goal">Daily Calories Goal</label>
                        <input type="number" class="form-control" id="daily-calories-goal" placeholder="e.g., 700" value="700">
                    </div>
                    <div class="form-group">
                        <label for="daily-workout-goal">Daily Workout Goal (minutes)</label>
                        <input type="number" class="form-control" id="daily-workout-goal" placeholder="e.g., 60" value="60">
                    </div>
                    <div class="form-group">
                        <label for="daily-distance-goal">Daily Distance Goal (km)</label>
                        <input type="number" class="form-control" id="daily-distance-goal" placeholder="e.g., 10" value="10" step="0.1">
                    </div>
                    <button type="submit" class="btn btn-primary">
                        <i class="fas fa-save"></i> Save Goals
                    </button>
                </form>
            </div>
        </div>
    </div>

    <script>
        // Data storage and initialization
        let fitnessData = {
            activities: [],
            goals: {
                dailySteps: 10000,
                dailyCalories: 700,
                dailyWorkout: 60,
                dailyDistance: 10
            }
        };

        // DOM Elements
        const tabs = document.querySelectorAll('.tab');
        const tabContents = document.querySelectorAll('.tab-content');
        const activityForm = document.getElementById('activity-form');
        const goalsForm = document.getElementById('goals-form');
        const recentActivitiesList = document.getElementById('recent-activities');
        const activityHistoryList = document.getElementById('activity-history');
        const clearHistoryBtn = document.getElementById('clear-history-btn');
        const addActivityBtn = document.getElementById('add-activity-btn');

        // Initialize the app
        function init() {
            loadData();
            setupEventListeners();
            updateDashboard();
            updateHistory();
            setupCharts();
            setCurrentDate();
        }

        // Load data from localStorage
        function loadData() {
            const savedData = localStorage.getItem('fitnessData');
            if (savedData) {
                fitnessData = JSON.parse(savedData);
            }
        }

        // Save data to localStorage
        function saveData() {
            localStorage.setItem('fitnessData', JSON.stringify(fitnessData));
        }

        // Set up event listeners
        function setupEventListeners() {
            // Tab navigation
            tabs.forEach(tab => {
                tab.addEventListener('click', () => {
                    const tabId = tab.getAttribute('data-tab');
                    
                    // Update active tab
                    tabs.forEach(t => t.classList.remove('active'));
                    tab.classList.add('active');
                    
                    // Show active content
                    tabContents.forEach(content => content.classList.remove('active'));
                    document.getElementById(tabId).classList.add('active');
                });
            });

            // Form submissions
            activityForm.addEventListener('submit', handleActivitySubmit);
            goalsForm.addEventListener('submit', handleGoalsSubmit);
            
            // Buttons
            clearHistoryBtn.addEventListener('click', clearHistory);
            addActivityBtn.addEventListener('click', () => {
                tabs.forEach(t => t.classList.remove('active'));
                tabContents.forEach(content => content.classList.remove('active'));
                
                document.querySelector('[data-tab="log-activity"]').classList.add('active');
                document.getElementById('log-activity').classList.add('active');
            });
        }

        // Handle activity form submission
        function handleActivitySubmit(e) {
            e.preventDefault();
            
            const activity = {
                id: Date.now(),
                type: document.getElementById('activity-type').value,
                duration: parseInt(document.getElementById('activity-duration').value),
                calories: parseInt(document.getElementById('activity-calories').value),
                steps: parseInt(document.getElementById('activity-steps').value) || 0,
                distance: parseFloat(document.getElementById('activity-distance').value) || 0,
                date: document.getElementById('activity-date').value,
                notes: document.getElementById('activity-notes').value
            };
            
            fitnessData.activities.push(activity);
            saveData();
            updateDashboard();
            updateHistory();
            
            // Reset form and show success message
            activityForm.reset();
            setCurrentDate();
            alert('Activity logged successfully!');
            
            // Switch to dashboard
            tabs.forEach(t => t.classList.remove('active'));
            tabContents.forEach(content => content.classList.remove('active'));
            
            document.querySelector('[data-tab="dashboard"]').classList.add('active');
            document.getElementById('dashboard').classList.add('active');
        }

        // Handle goals form submission
        function handleGoalsSubmit(e) {
            e.preventDefault();
            
            fitnessData.goals = {
                dailySteps: parseInt(document.getElementById('daily-steps-goal').value),
                dailyCalories: parseInt(document.getElementById('daily-calories-goal').value),
                dailyWorkout: parseInt(document.getElementById('daily-workout-goal').value),
                dailyDistance: parseFloat(document.getElementById('daily-distance-goal').value)
            };
            
            saveData();
            updateDashboard();
            alert('Goals updated successfully!');
        }

        // Update dashboard with current data
        function updateDashboard() {
            const today = new Date().toISOString().split('T')[0];
            const todayActivities = fitnessData.activities.filter(activity => activity.date === today);
            
            // Calculate totals for today
            const todaySteps = todayActivities.reduce((sum, activity) => sum + activity.steps, 0);
            const todayCalories = todayActivities.reduce((sum, activity) => sum + activity.calories, 0);
            const todayWorkout = todayActivities.reduce((sum, activity) => sum + activity.duration, 0);
            const todayDistance = todayActivities.reduce((sum, activity) => sum + activity.distance, 0);
            
            // Update today's stats
            document.getElementById('today-steps').textContent = todaySteps.toLocaleString();
            document.getElementById('today-calories').textContent = todayCalories;
            document.getElementById('today-workout').textContent = todayWorkout;
            document.getElementById('today-distance').textContent = todayDistance.toFixed(1);
            
            // Update progress bars and labels
            updateProgress('steps', todaySteps, fitnessData.goals.dailySteps);
            updateProgress('calories', todayCalories, fitnessData.goals.dailyCalories);
            updateProgress('workout', todayWorkout, fitnessData.goals.dailyWorkout);
            updateProgress('distance', todayDistance, fitnessData.goals.dailyDistance);
            
            // Update recent activities
            updateRecentActivities();
        }

        // Update progress bar and label
        function updateProgress(type, current, goal) {
            const percentage = goal > 0 ? Math.min(100, Math.round((current / goal) * 100)) : 0;
            
            document.getElementById(`${type}-progress`).style.width = `${percentage}%`;
            document.getElementById(`${type}-goal-text`).textContent = 
                `${percentage}% of ${goal.toLocaleString()} ${type === 'distance' ? 'km' : type === 'calories' ? '' : type === 'workout' ? 'min' : ''} goal`;
        }

        // Update recent activities list
        function updateRecentActivities() {
            // Sort activities by date (newest first) and take the last 5
            const recentActivities = [...fitnessData.activities]
                .sort((a, b) => new Date(b.date) - new Date(a.date))
                .slice(0, 5);
            
            recentActivitiesList.innerHTML = '';
            
            if (recentActivities.length === 0) {
                recentActivitiesList.innerHTML = '<li class="workout-item"><div class="workout-details"><p>No activities logged yet.</p></div></li>';
                return;
            }
            
            recentActivities.forEach(activity => {
                const li = document.createElement('li');
                li.className = 'workout-item';
                
                const iconClass = getActivityIcon(activity.type);
                const iconColor = getActivityColor(activity.type);
                
                li.innerHTML = `
                    <div class="workout-info">
                        <div class="workout-icon" style="background-color: ${iconColor}">
                            <i class="fas ${iconClass}"></i>
                        </div>
                        <div class="workout-details">
                            <h4>${formatActivityType(activity.type)}</h4>
                            <p>${activity.duration} min • ${activity.calories} calories • ${formatDate(activity.date)}</p>
                        </div>
                    </div>
                    <div class="workout-actions">
                        <button class="btn btn-outline delete-activity" data-id="${activity.id}">
                            <i class="fas fa-trash"></i>
                        </button>
                    </div>
                `;
                
                recentActivitiesList.appendChild(li);
            });
            
            // Add event listeners to delete buttons
            document.querySelectorAll('.delete-activity').forEach(button => {
                button.addEventListener('click', function() {
                    const id = parseInt(this.getAttribute('data-id'));
                    deleteActivity(id);
                });
            });
        }

        // Update activity history
        function updateHistory() {
            // Group activities by date
            const activitiesByDate = {};
            fitnessData.activities.forEach(activity => {
                if (!activitiesByDate[activity.date]) {
                    activitiesByDate[activity.date] = [];
                }
                activitiesByDate[activity.date].push(activity);
            });
            
            // Convert to array and sort by date (newest first)
            const dates = Object.keys(activitiesByDate).sort((a, b) => new Date(b) - new Date(a));
            
            activityHistoryList.innerHTML = '';
            
            if (dates.length === 0) {
                activityHistoryList.innerHTML = '<li class="history-item"><div class="history-date">No activities logged yet.</div></li>';
                return;
            }
            
            dates.forEach(date => {
                const activities = activitiesByDate[date];
                const totalSteps = activities.reduce((sum, activity) => sum + activity.steps, 0);
                const totalCalories = activities.reduce((sum, activity) => sum + activity.calories, 0);
                const totalDuration = activities.reduce((sum, activity) => sum + activity.duration, 0);
                const totalDistance = activities.reduce((sum, activity) => sum + activity.distance, 0);
                
                const li = document.createElement('li');
                li.className = 'history-item';
                
                li.innerHTML = `
                    <div class="history-date">${formatDate(date)}</div>
                    <div class="history-stats">
                        <div class="history-stat">
                            <div class="history-value">${totalSteps.toLocaleString()}</div>
                            <div class="history-label">Steps</div>
                        </div>
                        <div class="history-stat">
                            <div class="history-value">${totalCalories}</div>
                            <div class="history-label">Calories</div>
                        </div>
                        <div class="history-stat">
                            <div class="history-value">${totalDuration}</div>
                            <div class="history-label">Minutes</div>
                        </div>
                        <div class="history-stat">
                            <div class="history-value">${totalDistance.toFixed(1)}</div>
                            <div class="history-label">Km</div>
                        </div>
                    </div>
                `;
                
                activityHistoryList.appendChild(li);
            });
        }

        // Delete an activity
        function deleteActivity(id) {
            if (confirm('Are you sure you want to delete this activity?')) {
                fitnessData.activities = fitnessData.activities.filter(activity => activity.id !== id);
                saveData();
                updateDashboard();
                updateHistory();
            }
        }

        // Clear all history
        function clearHistory() {
            if (confirm('Are you sure you want to clear all activity history? This action cannot be undone.')) {
                fitnessData.activities = [];
                saveData();
                updateDashboard();
                updateHistory();
            }
        }

        // Set up charts
        function setupCharts() {
            const weeklyCtx = document.getElementById('weeklyChart').getContext('2d');
            
            // Calculate weekly data (last 7 days)
            const dates = [];
            const stepsData = [];
            const caloriesData = [];
            
            for (let i = 6; i >= 0; i--) {
                const date = new Date();
                date.setDate(date.getDate() - i);
                const dateString = date.toISOString().split('T')[0];
                dates.push(formatDate(dateString, true));
                
                const dayActivities = fitnessData.activities.filter(activity => activity.date === dateString);
                stepsData.push(dayActivities.reduce((sum, activity) => sum + activity.steps, 0));
                caloriesData.push(dayActivities.reduce((sum, activity) => sum + activity.calories, 0));
            }
            
            new Chart(weeklyCtx, {
                type: 'bar',
                data: {
                    labels: dates,
                    datasets: [
                        {
                            label: 'Steps',
                            data: stepsData,
                            backgroundColor: '#4ade80',
                            borderColor: '#22c55e',
                            borderWidth: 1,
                            yAxisID: 'y'
                        },
                        {
                            label: 'Calories',
                            data: caloriesData,
                            backgroundColor: '#f59e0b',
                            borderColor: '#d97706',
                            borderWidth: 1,
                            yAxisID: 'y1'
                        }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        y: {
                            type: 'linear',
                            display: true,
                            position: 'left',
                            title: {
                                display: true,
                                text: 'Steps'
                            }
                        },
                        y1: {
                            type: 'linear',
                            display: true,
                            position: 'right',
                            title: {
                                display: true,
                                text: 'Calories'
                            },
                            grid: {
                                drawOnChartArea: false
                            }
                        }
                    }
                }
            });
        }

        // Helper functions
        function getActivityIcon(type) {
            const icons = {
                walking: 'fa-walking',
                running: 'fa-running',
                cycling: 'fa-bicycle',
                swimming: 'fa-swimmer',
                strength: 'fa-dumbbell',
                yoga: 'fa-spa',
                other: 'fa-heartbeat'
            };
            return icons[type] || 'fa-heartbeat';
        }

        function getActivityColor(type) {
            const colors = {
                walking: '#4361ee',
                running: '#ef4444',
                cycling: '#f59e0b',
                swimming: '#4cc9f0',
                strength: '#3a0ca3',
                yoga: '#4ade80',
                other: '#6c757d'
            };
            return colors[type] || '#6c757d';
        }

        function formatActivityType(type) {
            return type.charAt(0).toUpperCase() + type.slice(1);
        }

        function formatDate(dateString, short = false) {
            const date = new Date(dateString);
            const today = new Date();
            const yesterday = new Date(today);
            yesterday.setDate(yesterday.getDate() - 1);
            
            if (date.toDateString() === today.toDateString()) {
                return 'Today';
            } else if (date.toDateString() === yesterday.toDateString()) {
                return 'Yesterday';
            } else if (short) {
                return date.toLocaleDateString('en-US', { month: 'short', day: 'numeric' });
            } else {
                return date.toLocaleDateString('en-US', { weekday: 'short', month: 'short', day: 'numeric' });
            }
        }

        function setCurrentDate() {
            document.getElementById('activity-date').value = new Date().toISOString().split('T')[0];
        }

        // Initialize the app when DOM is loaded
        document.addEventListener('DOMContentLoaded', init);
    </script>
</body>
</html>
