1.Architecture Overview

.Frontend (React): UI for login, AI chat, to-do list, resources
.Backend (Node.js + Express): Handles API requests, user auth, AI API calls
.Database (MongoDB): Stores user info, progress, notes, tasks
.Cloud Storage (AWS S3): Stores any files or attachments
.AI API: Generates explanations, code suggestions, and learning resources

2. UI Screens (Simple)

1.Login / Signup Screen
.Email/GitHub OAuth login
.“Forgot password” option

2.Dashboard
.Welcome message with username
.Overview of progress and tasks
.Search bar for coding topics

3.AI Learning Chat
.Input coding questions
.Output: explanation + code snippet + resource links

4.To-Do & Productivity Panel
.Add tasks, set deadlines, mark as complete
.Optional diary notes for completed tasks

5.Resource Library
.Browse tutorials, documentation links, and code examples
.Filter by language, topic, difficulty

3. Key Features Flow

AI Learning Flow:
User types question -> Backend sends request to AI API -> Receives explanation & code -> Displayed in chat UI

To-Do Flow:
Add task -> Save in MongoDB -> Show in Dashboard -> User marks complete -> Optional diary note

4.Tech Stack Rationale

.React.js → Responsive, dynamic UI
.Node.js + Express → Lightweight backend, easy API integration
.MongoDB → Flexible JSON-like structure for tasks and progress
.AWS S3 → Store files, scalable
.AWS EC2 / Amplify → Hosting and cloud scalability
.OpenAI / AI API → Core intelligence for learning assistant