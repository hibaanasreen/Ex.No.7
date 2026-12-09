# EX.NO.7 – DEVELOPMENT OF A PROMPT-BASED PERSONAL PRODUCTIVITY ASSISTANT

# Date: 06/12/2026  
# Register No.: 212224040117

## AIM

To develop a prompt-based application using ChatGPT to organize daily tasks, schedule reminders, suggest wellness tips, and answer general queries. To demonstrate the progression from simple to advanced prompt designs and understand how Large Language Models (LLMs) can be used to create a personalized productivity assistant.

## AI TOOLS REQUIRED

1. ChatGPT
2. Python (Optional – for command-line simulation)
3. Google Calendar or any calendar application (Optional)
4. Text editor or Jupyter Notebook

## EXPLANATION

A Personal Productivity Assistant is an AI-powered application designed to help users manage their daily activities efficiently. It uses natural language processing to understand user instructions and generate useful responses.

The assistant can organize tasks, identify priorities, schedule activities, provide reminders, suggest wellness tips, and answer general questions.

By using prompt engineering techniques, the assistant can be improved from a simple question-answering system into an intelligent personal assistant.

### Main Features

1. **Daily Task Manager:** Accepts tasks through natural language, organizes them based on priority and deadlines, and provides pending-task summaries.
2. **Smart Scheduler:** Helps plan daily activities, identifies overlapping schedules, and suggests suitable time slots.
3. **Wellness Tips Generator:** Provides suggestions related to hydration, exercise, sleep, and screen-time breaks.
4. **General Query Assistant:** Answers everyday questions and provides useful information.
5. **Preference Adaptation:** Uses user feedback and available conversation context to adjust future responses.

## PROCEDURE

### Step 1: Define the Core Requirements

The personal productivity assistant should perform the following activities:

- Accept daily tasks from users.
- Categorize tasks based on priority.
- Organize activities according to deadlines.
- Suggest a suitable daily schedule.
- Provide wellness recommendations.
- Adapt responses based on user feedback.

### Step 2: Construct Different Prompts

**Prompt 1 – Simple Prompt**

"Act as a personal assistant and help me organize my daily tasks."

**Sample Output:**

Your daily tasks can be organized into three categories:

1. High Priority – Complete important assignments.
2. Medium Priority – Attend meetings and review study materials.
3. Low Priority – Organize files and check general updates.

**Analysis:** The simple prompt provides a basic task organization response but does not collect detailed information or create a personalized schedule.

---

**Prompt 2 – Detailed Prompt**

"Act as a productivity assistant. Organize my daily activities based on priority and time. My tasks are completing a college assignment, preparing for an interview, attending my internship, and exercising. Create a practical daily schedule."

**Sample Output:**

| Time | Activity | Priority |
|---|---|---|
| 6:00 AM – 7:00 AM | Exercise and morning routine | Medium |
| 8:00 AM – 5:00 PM | Internship activities | High |
| 6:00 PM – 7:00 PM | Interview preparation | High |
| 7:00 PM – 8:00 PM | Complete college assignment | High |
| 8:00 PM – 8:30 PM | Review pending tasks | Medium |

**Analysis:** The detailed prompt provides a structured timetable based on the activities supplied by the user. The schedule is an example and should be adjusted to the user's actual working hours.

---

**Prompt 3 – Role-Based Prompt**

"You are an expert personal productivity coach. Help me manage my academic activities, internship responsibilities, interview preparation, and personal wellness. Give practical suggestions and organize my tasks based on urgency and importance."

**Sample Output:**

**Productivity Report**

1. Academic Activities:
   - Complete pending assignments.
   - Revise important technical subjects.

2. Internship Responsibilities:
   - Review assigned work.
   - Maintain a daily activity record.

3. Interview Preparation:
   - Practice technical questions.
   - Improve communication skills.

4. Personal Wellness:
   - Take regular breaks.
   - Maintain proper hydration.
   - Get sufficient sleep.

**Analysis:** The role-based prompt gives the AI a specific responsibility and produces more relevant recommendations.

---

**Prompt 4 – Advanced Prompt with Preference Adaptation**

"You are my intelligent personal productivity assistant. First, understand my available time, tasks, deadlines, and preferences. Organize my activities using high, medium, and low priorities. Create a realistic timetable, identify schedule conflicts, suggest wellness breaks, and provide a short end-of-day progress report. If I give feedback, adjust future recommendations based on the information available in our conversation. Do not assume that reminders have been scheduled unless a reminder service is connected."

**Sample Output:**

**Personal Productivity Dashboard**

**Today's Task List**

| Task | Priority | Status |
|---|---|---|
| Complete college assignment | High | Pending |
| Prepare for technical interview | High | In Progress |
| Review internship work | Medium | Pending |
| Exercise | Medium | Pending |

**Suggested Actions:**
- Complete the most urgent assignment first.
- Allocate dedicated time for interview preparation.
- Review internship work before the end of the day.

**Wellness Suggestions:**
- Drink water regularly.
- Take a short break after prolonged screen use.
- Include light physical activity in your routine.

**Preference Adaptation:**

If the user says, "I prefer studying in the evening," the assistant can prioritize evening study sessions in subsequent schedules, provided that preference remains available in the conversation or memory.

**Analysis:** The advanced prompt combines task management, scheduling, wellness recommendations, and preference adaptation in a single application.

### Step 3: Simulate Natural User Interaction

**Example Conversation**

**User:** I have three tasks today: complete my assignment, prepare for an interview, and revise mechanical engineering subjects.

**AI Assistant:**
Your tasks have been organized according to priority:

1. Complete the assignment – High Priority.
2. Prepare for the interview – High Priority.
3. Revise mechanical engineering subjects – Medium Priority.

**User:** I have only two hours available.

**AI Assistant:**
Here is a suggested two-hour schedule:

| Duration | Activity |
|---|---|
| 45 minutes | Complete the assignment |
| 45 minutes | Interview preparation |
| 30 minutes | Mechanical engineering revision |

**User:** Add a short break.

**AI Assistant:**
You can take a 5-minute break between activities. Reduce the remaining study time slightly to keep the total schedule within two hours.

### Step 4: Collect User Feedback

The assistant collects feedback to improve its recommendations.

**Example:**

User Feedback: "I prefer short study sessions with regular breaks."

Updated Assistant Response:

- Divide long tasks into smaller sessions.
- Include short breaks between sessions.
- Provide a simple progress summary.
- Avoid creating an overloaded timetable.

### Step 5: Implement Basic Memory Simulation

The assistant can use available conversation context to retain preferences during an interaction.

**Example Preference Information:**

- Preferred study time: Evening.
- Preferred schedule: Short study sessions.
- Break preference: Regular short breaks.
- Task priority: Academic deadlines and interview preparation.

**Expected Behaviour:** When the user requests a new timetable, the assistant can use these available preferences to generate a more suitable schedule. Persistent memory or external storage would be required to retain preferences across independent sessions.

## OPTIONAL: SIMPLE PYTHON COMMAND-LINE SIMULATION

The following Python program demonstrates a basic task manager. It is a simple prototype and does not connect to ChatGPT or schedule real notifications.

```python
tasks = []

def add_task():
    task = input("Enter your task: ")
    priority = input("Enter priority (High/Medium/Low): ")

    tasks.append({
        "task": task,
        "priority": priority
    })

    print("Task added successfully!")

def view_tasks():
    print("\n--- DAILY TASK LIST ---")

    if not tasks:
        print("No tasks available.")
        return

    for i, item in enumerate(tasks, 1):
        print(
            f"{i}. {item['task']} "
            f"- Priority: {item['priority']}"
        )

while True:
    print("\n1. Add Task")
    print("2. View Tasks")
    print("3. Exit")

    choice = input("Select an option: ")

    if choice == "1":
        add_task()
    elif choice == "2":
        view_tasks()
    elif choice == "3":
        print("Thank you for using the assistant!")
        break
    else:
        print("Invalid option. Try again.")
```

**Sample Output:**

```text
1. Add Task
2. View Tasks
3. Exit

Select an option: 1

Enter your task: Complete college assignment
Enter priority (High/Medium/Low): High

Task added successfully!

Select an option: 2

--- DAILY TASK LIST ---
1. Complete college assignment - Priority: High
```

## STEP 6: EVALUATION OF PROMPT DESIGNS

| Prompt Type | Main Purpose | Output Quality |
|---|---|---|
| Simple Prompt | Basic task organization | Basic |
| Detailed Prompt | Task scheduling | Good |
| Role-Based Prompt | Personalized assistance | Very Good |
| Advanced Prompt | Complete productivity management | Excellent |

*The output-quality descriptions are qualitative evaluations of the example prompts, not measured benchmark scores.*

## RESULT ANALYSIS

The experiment demonstrates how different prompt designs affect the quality and usefulness of an AI-powered personal productivity assistant.

- Simple prompts provide general responses.
- Detailed prompts generate structured schedules.
- Role-based prompts produce responses suited to a specific responsibility.
- Advanced prompts combine multiple features and use available user preferences.

The Python prototype demonstrates basic task entry and display. Actual notifications, calendar integration, and persistent memory require additional services or implementation.


## CONCLUSION

The experiment successfully demonstrates the development of a prompt-based personal productivity assistant using ChatGPT. Different prompting techniques, including simple, detailed, role-based, and advanced prompts, were used to organize daily tasks, prepare schedules, generate wellness suggestions, and adapt responses based on user feedback.

The exercise helped demonstrate how Large Language Models can be applied to practical everyday problems through effective prompt engineering.

## RESULT

Thus, a prototype concept of a Personal Productivity Assistant was developed successfully using ChatGPT. The experiment demonstrated the progression from simple to advanced prompt designs and their application in daily task management, smart scheduling, wellness suggestions, and personalized assistance.
