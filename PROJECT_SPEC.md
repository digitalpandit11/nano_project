***# Smart Task Board – Nano Project***



***## Goal***

***Create a small learning project to establish a clean foundation using:***



***Laravel + Vue 3 + Vite + Tailwind CSS + Headless UI***



***This project is for understanding architecture, not for production.***



***---***



***## Tech Stack***



***Backend:***

***- Laravel latest***

***- Laravel Breeze (session auth)***

***- MySQL***



***Frontend:***

***- Vue 3 (Composition API)***

***- Vite***

***- Tailwind CSS***

***- Headless UI (Vue)***



***---***



***## Architecture Rules***



***1. Laravel handles:***

   ***- Authentication***

   ***- Layout shell***

   ***- Permissions (later)***

   ***- API endpoints***



***2. Vue handles:***

   ***- Tables***

   ***- Filters***

   ***- Modals***

   ***- Forms***

   ***- Interactions***



***3. Use hybrid approach:***

   ***- web routes → return Blade***

   ***- api routes → return JSON***

   ***- Vue mounts inside Blade***



***4. Business logic must be in:***

   ***- Services, not controllers***



***5. Frontend must be:***

   ***- Component-based***

   ***- API-driven***

   ***- No inline messy JS***



***---***



***## Entities***



***User***  

***Project***  

***Task***  



***Task fields:***

***- id***

***- project\_id***

***- title***

***- status (todo, doing, done)***

***- priority (low, medium, high)***

***- due\_date***

***- created\_at***



***---***



***## Required Screens***



***1. Auth (Laravel Breeze)***

***2. App layout (sidebar + header)***

***3. Project list (simple)***

***4. Task board:***

   ***- Filter by project***

   ***- Filter by status***

   ***- Search by title***

   ***- Table view***

***5. Task modal:***

   ***- Create task***

   ***- Edit task***

***6. Dashboard:***

   ***- Total tasks***

   ***- Pending tasks***

   ***- Completed tasks***



***---***



***## UI Rules***



***- Tailwind controls layout, spacing, colors***

***- Headless UI used for:***

  ***- Modal***

  ***- Dropdown***

***- No Bootstrap***

***- No jQuery***



***---***



***## What to generate***



***1. Fresh Laravel app***

***2. Breeze auth***

***3. Vue + Vite setup***

***4. Tailwind configured***

***5. Base layout***

***6. Database migrations***

***7. API structure***

***8. Example service class***

***9. One working flow:***

   ***Task list → create → edit → filter***



***---***



***## Focus***



***- Clean folder structure***

***- Clear separation of concerns***

***- Reusable Vue components***

***- API-based data flow***

***- Easy to extend***



***---***



***## Do NOT***



***- Overbuild***

***- Add roles/permissions***

***- Add notifications***

***- Add real-time***

***- Add complex UI themes***



***This is a foundation exercise only.***



