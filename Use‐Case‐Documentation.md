## System Actors


## Use-Case UML
<img width="826" height="676" alt="Screenshot 2026-02-01 155753" src="https://github.com/user-attachments/assets/bb4b8438-a94b-499b-8c66-8aa69e232076" />
# Use-Case Templates

## Global Use Case: ......
## User Use Cases

---

### Use Case 1: Manage Events and Shared Calendar

**Name:** Manage Events and Shared Calendar  

**Brief Description:**  
Allows the manager to create, update, or cancel events, activities, and staff birthdays in a centralized shared calendar.

**Actors:**  
- Manager

**Preconditions:**  
- The Manager is logged into the system.

**Basic Flow:**  
1. The Manager accesses the **Calendar** or **Event Management** tab.  
2. The system displays a monthly view of all team activities and events.  
3. The Manager selects **Create Event** and enters event details (name, date, description).  
4. The system saves the event and updates the shared calendar for all relevant staff.

**Exception Flows:**  
- Invalid or missing event details → the system prompts the Manager to correct the input.

**Postconditions:**  
- The event is visible to all authorized users, preventing missed activities.

---

### Use Case 2: Assign Volunteers to Shifts

**Name:** Assign Volunteers to Shifts  

**Brief Description:**  
Matching registered volunteers to specific shifts or events based on their availability.

**Actors:**  
- Manager

**Preconditions:**  
- Events exist in the calendar.  
- Volunteers are registered in the system database.

**Basic Flow:**  
1. The Manager navigates to the **Assignments (שיבוצים)** section.  
2. The system displays scheduled events and available volunteers.  
3. The Manager selects a volunteer and assigns them to a specific shift.  
4. The system records the assignment and updates the volunteer’s personal schedule.

**Exception Flows:**  
- Volunteer unavailable → the system prevents assignment and displays a warning.

**Postconditions:**  
- The shift is staffed and documented for attendance tracking.

---

### Use Case 3: Manage Group Attendance

**Name:** Manage Group Attendance  

**Brief Description:**  
The Guide records attendance of group members and volunteers during an event using a mobile device.

**Actors:**  
- Guide (מדריך)

**Preconditions:**  
- The Guide is logged into the system.  
- The Guide is assigned to the relevant group or event.

**Basic Flow:**  
1. The Guide opens the system on a mobile device.  
2. The Guide selects the current group or event.  
3. The system displays a list of assigned members and volunteers.  
4. The Guide marks each individual as **Present** or **Absent**.  
5. The system saves attendance data in real time.

**Exception Flows:**  
- Network issue → data is cached locally and synced when connection is restored.

**Postconditions:**  
- Attendance is stored digitally, replacing paper or WhatsApp-based records.

---

### Use Case 4: System Registration

**Name:** System Registration  

**Brief Description:**  
A new volunteer submits personal details and availability to join the organization’s database.

**Actors:**  
- Registered User (נרשם)

**Preconditions:**  
- The user accesses the centralized registration website.

**Basic Flow:**  
1. The user selects **Registration (הרשמה)**.  
2. The user enters personal details, contact information, and availability.  
3. The system validates the information.  
4. The system creates a new volunteer profile.

**Exception Flows:**  
- Invalid or missing information → the system requests correction before submission.

**Postconditions:**  
- The volunteer is stored in the system and available for assignment.

---

### Use Case 5: Generate Activity and Attendance Reports

**Name:** Generate Activity and Attendance Reports  

**Brief Description:**  
The Manager generates detailed reports on assignments, attendance history, and overall activity.

**Actors:**  
- Manager

**Preconditions:**  
- Event, assignment, and attendance data exist in the system.

**Basic Flow:**  
1. The Manager navigates to the **Reports** or **Data Management** section.  
2. The Manager selects report type and date range.  
3. The system aggregates relevant data.  
4. The system generates and displays the report.  
5. The Manager exports the report.

**Exception Flows:**  
- No data for selected range → the system displays an informative message.

**Postconditions:**  
- Formal reports are available, replacing informal tracking methods.

