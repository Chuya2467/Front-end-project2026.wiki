# How It Works

### Data Binding
The app uses two-way data binding (ngModel) to capture user input and update task status.

### Routing 
Angular Router used to navigate between pages (Home, Add Task, Presets).

### HTTP Requests
Preset tasks are loaded from JSON file using HttpClient and Observables.

### Storage 
Tasks are saved locally using Ionic Storage, allowing persistence between sessions.

### Notifications
Capacitor Local Notifications are triggered when the user returns to the Home page, displaying pending tasks.