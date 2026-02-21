Welcome to the CS690-FinalProject-DogCareLog wiki!

## Assigned Scenario

```txt
A Day in the Life of Alex

Morning

Alex is running late for work again. Before rushing out the door, they glance at their dog, Max, 
wagging his tail by the leash. “I’ll take you for a walk tonight, buddy,” Alex promises.

Alex quickly fills Max’s food bowl but wonders if they’re feeding him too much. 
“I think this is the right amount,” they mutter, but they’re not sure when Max last ate.

Late Morning

At work, Alex gets a text from their roommate: “Did you walk Max this morning, 
or should I take him out now?” Alex pauses, trying to remember. “Go ahead and take him now,” 
they reply, realizing there’s no way to check who walked Max last.

Lunch

During lunch, Alex scrolls through a pet care forum. A post catches their eye: 
“How often should I feed my dog? Tips for walking schedules.” Alex thinks about 
how Max sometimes seems overfed and how walks have become inconsistent.

They consider creating a schedule but feel overwhelmed at the thought of managing it.

Afternoon

On the way home, Alex stops by the pet store to grab more dog food. Standing in the aisle, they 
can’t remember how much food is left in the bag at home. They buy a new one anyway, just to be safe.

Evening

Back home, Alex finds their roommate in the living room, playing with Max. 
“Did you feed him already?” Alex asks. Their roommate nods, and Alex realizes they fed him 
this morning too. “We really need to keep track of this,” Alex says, looking at Max happily 
wagging his tail.
```

## Business Requirements

We create a software that helps Alex and their roommate to track when the last time their dog Max was fed to avoid overfeeding Max and track when the last time Max was walked to maintain a consistent walking schedule. The goal is to track dog care activities and manage a consistent schedule.

## Use Cases

- UC1: Log Dog Feeding Event (HIGH)
- UC2: Log Dog Walking Event (HIGH)
- UC3: View Last Activities (HIGH)
- UC4: Check If Dog Needs Food (MEDIUM)
- UC5: View Full Log History (LOW)

### ID: UC1: Log Dog Feeding Event (HIGH)

- Actor: Alex and their roommate
- Flow:
  1. The software displays the menu of options:

  ```txt
  1. Feed Dog
  2. Walk Dog
  3. View Last Activities
  4. Check If Dog Needs Food
  5. View Full Log History
  6. Exit
  ```

  2. User selects option 1
  3. If within 4 hours of last feed, system gives warning. Else, System prompts "Who fed the dog?"
  4. User inputs name
  5. System prompts "How many grams of food?"
  6. User inputs amount
  7. System saves "Fed [Amount] grams at [Time] by [Name]" to `doglog.txt` and displays it on console

- Frequency of use (Feed Dog): 2-3 times daily (high frequency)

#### Functional Requirements for UC1
  - [FR1: System must allow the user to select "Feed Dog" and timestamp the action (HIGH)](https://github.com/thinh-mazeika/CS690-FinalProject-DogCareLog/issues/2)
  - [FR2: System must log who (Alex or Roommate) performed the feeding (HIGH)](https://github.com/thinh-mazeika/CS690-FinalProject-DogCareLog/issues/3)

### ID: UC2: Log Dog Walking Event (HIGH)

- Actor: Alex and their roommate
- Flow:
  1. The software displays the menu of options:

  ```txt
  1. Feed Dog
  2. Log Walking
  3. View Last Activities
  4. Check If Dog Needs Food
  5. View Full Log History
  6. Exit
  ```

  2. User selects option 2
  3. System prompts "Who walked the dog?"
  4. User inputs name
  5. System prompts "How many minutes of walk?"
  6. User inputs minutes
  6. System saves "Walked for [Duration] minutes at [Time] by [Name]" to `doglog.txt` and displays it on console

- Frequency of use (Walk Dog): 2-3 times daily (high frequency)

#### Functional Requirements for UC2
  - [FR3: System must allow the user to select "Walk Dog" and timestamp the action.(HIGH)](https://github.com/thinh-mazeika/CS690-FinalProject-DogCareLog/issues/4)
  - [FR4: System must log who (Alex or Roommate) performed the walk.(HIGH)](https://github.com/thinh-mazeika/CS690-FinalProject-DogCareLog/issues/5)

### ID: UC3: View Last Activities (HIGH)

- Actor: Alex and their roommate
- Flow:
  1. The software displays the menu of options:

  ```txt
  1. Feed Dog
  2. Log Walking
  3. View Last Activities
  4. Check If Dog Needs Food
  5. View Full Log History
  6. Exit
  ```

  2. User selects option 3
  3. System reads `doglog.txt`
  4. System parses the last "Fed" and last "Walked" lines
  5. System prints: "Last fed: [Time] by [Name] | Last walked: [Time] by [Name]

- Frequency of use (View Last Activities): 1-3 times daily (medium frequency)

#### Functional Requirements for UC3
   - [FR5: System must display the most recent feeding time (HIGH)](https://github.com/thinh-mazeika/CS690-FinalProject-DogCareLog/issues/6)
   - [FR6: System must display the most recent walking time (HIGH)](https://github.com/thinh-mazeika/CS690-FinalProject-DogCareLog/issues/7)
### ID: UC4: Check If Dog Needs Food (MEDIUM)

- Actor: Alex and their roommate
- Flow:
  1. The software displays the menu of options:

  ```txt
  1. Feed Dog
  2. Log Walking
  3. View Last Activities
  4. Check If Dog Needs Food
  5. View Full Log History
  6. Exit
  ```

  2. User selects option 4
  3. System checks last "Fed" time
  4. If < 4 hours, output: "Dog was fed recently ([Time])"
  5. If > 8 hours, output: "Dog needs feeding!"

- Frequency of use (Check If Dog Needs Food): 1-3 times daily (medium frequency)

#### Functional Requirements for UC4
  - [FR7: System must calculate the time difference between now and the last feeding (MEDIUM)](https://github.com/thinh-mazeika/CS690-FinalProject-DogCareLog/issues/8)
  - [FR8: System must warn if the dog was fed within the last 4 hours (avoid overfeeding) or if it has been too long (MEDIUM)](https://github.com/thinh-mazeika/CS690-FinalProject-DogCareLog/issues/9)

### ID: UC5: View Full Log History (LOW)

- Actor: Alex and their roommate
- Flow:
  1. The software displays the menu of options:

  ```txt
  1. Feed Dog
  2. Log Walking
  3. View Last Activities
  4. Check If Dog Needs Food
  5. View Full Log History
  6. Exit
  ```

  2. User selects option 5
  3. System opens `doglog.txt`
  4. System prints all lines to the console

- Frequency of use (View Full Log History): Weekly (low frequency)

#### Functional Requirements for UC5
  - [FR9: System must display all historical logs from doglog.txt (LOW)](https://github.com/thinh-mazeika/CS690-FinalProject-DogCareLog/issues/10)
  - [FR10: System must format the output to show Type, Time, and Name for each line.(LOW)](https://github.com/thinh-mazeika/CS690-FinalProject-DogCareLog/issues/11)
#### Non-Functional Requirements

- [NFR1: Reliability and Data Persistence (File IO)](https://github.com/thinh-mazeika/CS690-FinalProject-DogCareLog/issues/1): The system shall save all entries to `doglog.txt` immediately upon input using File.AppendAllText() to prevent data loss.
- [NFR2: Usability (Spectre.Control)](https://github.com/thinh-mazeika/CS690-FinalProject-DogCareLog/issues/12): The interface must use Spectre.Console's Prompt and Table features to make data entry and viewing intuitive and clear, reducing errors when logging.
- [NFR3:  Performance/Simplicity](https://github.com/thinh-mazeika/CS690-FinalProject-DogCareLog/issues/13): The application must load and display log data in under 1 second, as the log file is small (simple text file), ensuring a fast experience.

## Constraints

- The UI will be console-based.
- You have to use dotnet latest version (10 currently)

## Prototype
- Requirements visualization
<img width="2013" height="923" alt="requirements excalidraw" src="https://github.com/user-attachments/assets/2768683c-03f9-4074-b6b5-9c599ea49203" />

- Application sketch
<img width="659" height="650" alt="requirements excalidraw" src="https://github.com/user-attachments/assets/eb676b18-fd6c-479e-bac7-4bfb4b4a364c" />


## Prioritization

```txt
- UC1: Log Dog Feeding Event (HIGH)
- UC2: Log Dog Walking Event (HIGH)
- UC3: View Last Activities (HIGH)
- UC4: Check If Dog Needs Food (MEDIUM)
- UC5: View Full Log History (LOW)
```

- **Prioritization Reasoning**:
  - High (UC1, UC2, UC3): These are core, daily tasks. If these fail, the dog might not get fed or walked, or the roommate won't know if the dog was already fed.
  - Medium (UC4): This is a convenience feature. The system works without it, but it provides active care (Check If Dog Needs Food).
  - Low (UC5): This is a convenience feature. The system works without it, but it enhances the user experience (View Full Log History).

### Design
[Design Wiki](https://github.com/thinh-mazeika/CS690-FinalProject-DogCareLog/wiki/Design)