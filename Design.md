### Requirements Overview
- **Business Requirement**: We create a software that helps Alex and their roommate to track when the last time their dog Max was fed to avoid overfeeding Max and track when the last time Max was walked to maintain a consistent walking schedule. The goal is to track dog care activities and manage a consistent schedule.
- [Requirements Wiki Link](https://github.com/thinh-mazeika/CS690-FinalProject-DogCareLog/wiki/Requirements)

### Domain Model
  > - Domain model has at least five classes representing the core concepts.
<img width="640" height="467" alt="domain model" src="https://github.com/user-attachments/assets/4b9a328e-e235-448a-9deb-71ee5ae508c7" />

### Activity Diagram
  > - **UC1: Feed Dog**: System logs timestamp and user. If within 4 hours of last feed, gives warning.
<img width="640" height="467" alt="Feed Dog" src="https://github.com/user-attachments/assets/3288dddb-63db-4fea-a4de-0fa111271655" />

  > - **UC2: Walk Dog**: System logs timestamp and user
<img width="640" height="467" alt="Walk Dog" src="https://github.com/user-attachments/assets/adcacb48-3ee6-451e-8474-d01dcec61e28" />

  > - **UC3: View Last Activities**: Displays most recent feeding/walking time.
<img width="640" height="467" alt="View Last" src="https://github.com/user-attachments/assets/43c51439-869a-4c3b-98c7-1285d4c6b6d1" />
  
  > - **UC4: Check If Dog Needs Food**: Calculates time difference to inform user
<img width="640" height="467" alt="Needs Food" src="https://github.com/user-attachments/assets/5c017946-5070-41dd-934c-ad45b3e84a78" />

  > - **UC5: View Full Log History**: Reads `doglog.txt` and formats output.
<img width="640" height="467" alt="View History" src="https://github.com/user-attachments/assets/e687a43b-090c-4d59-9844-e926053517c9" />

### User Interface Design
> - UI Design for any UI. This is complementary to the activity diagrams but it might have additional UI features.
> - **UC1: Feed Dog**: System logs timestamp and user. If within 4 hours of last feed, gives warning. `First time` from the UI means when there is no `doglog.txt` and there is no data yet.
<img width="546" height="816" alt="UC1-1st" src="https://github.com/user-attachments/assets/bb8ebe5c-4e15-478d-b1ac-8a3699f0584e" />

> - **UC2: Walk Dog**: System logs timestamp and user.
<img width="501" height="810" alt="UC2-UI" src="https://github.com/user-attachments/assets/666fe9a6-23e2-478a-8a1a-1227a9ebd596" />

> - **UC3: View Last Activities**: Displays most recent feeding/walking time.`First time` from the UI means when there is no `doglog.txt` and there is no data yet.
<img width="607" height="675" alt="UC3-1st" src="https://github.com/user-attachments/assets/176445c5-4c35-4253-8b42-f057c31cc71f" />

> - **UC4: Check If Dog Needs Food**: Calculates time difference to inform user. `First time` from the UI means when there is no `doglog.txt` and there is no data yet.
<img width="602" height="665" alt="UC4-1st" src="https://github.com/user-attachments/assets/65fabe4a-d89a-4409-8376-bfc4042f0d9f" />

> - **UC5: View Full Log History**: Reads `doglog.txt` and formats output. `First time` from the UI means when there is no `doglog.txt` and there is no data yet.
<img width="581" height="663" alt="UC5-1st" src="https://github.com/user-attachments/assets/7ba0cb15-d22a-4bb2-afdf-a8e695e70ebd" />

### Architecture
- A simple 3-tier structure within a single C# console application project to ensure separation of concerns, suitable for a small command-line utility.
  - **UI/Presentation (Program.cs)**: Handles console input/output, displays menus, and shows recent activities.
  - **Business Logic Layer (Dog.cs, ActivityLog.cs)**: Handles the "4-hour-rule" for feeding, calculates time differences, and processes data.
  - **Data Access Layer (LogManager.cs)**: Manages read/write operations to `doglog.txt`

<img width="640" height="1272" alt="architecture" src="https://github.com/user-attachments/assets/a3648085-b352-42b8-8425-4ec54e1b8a96" />

