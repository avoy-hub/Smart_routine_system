# Smart_routine_system
​CampusGuest — University Guest Management System
​CampusGuest is a web-based event and hospitality management system built to organize visiting university teams, coaches, and guests during inter-university events and programming contests. It provides a smooth, mobile-friendly portal for guests to check their room allocations, meal schedules, and event timelines while giving organizers a secure, real-time Admin Database Manager.
​ Live Demo: https://campus-guest-system.web.app
​Key Features
​1. Guest Portal & Multi-Step Verification
​Clean University Dropdown & 2-Step Login: Guests enter their Full Name, Personal Email, and select their University from a live dropdown list, followed by a 4-digit Email OTP verification (powered by EmailJS).
​Strict Gender-Segregated Access: After OTP verification, guests choose their Gender (Male / Female) and enter their university's specific Gender Passcode to view only the accommodations and contacts assigned to their university and gender.
​Permanent Email Locking: Once a guest verifies an email, it is permanently bound to that specific University and Gender in the database so the same email cannot be misused to access another university or opposite-gender room details.
​Admin Universal Guest Preview: Authorized admin emails automatically bypass the single-university/gender lock on the Guest Portal, allowing organizers to inspect any university's Male or Female guest view anytime.
​2. Mobile-Friendly Navigation & Session Persistence
​Step-by-Step Back Button Support: Synced with the browser History API (pushState / popstate) so pressing the Back button on a phone or browser steps backward cleanly through tabs, settings, and forms instead of abruptly exiting the app.
​Persistent Active Sessions: Logged-in guests and admins stay signed in across page refreshes and accidental back navigation without re-entering OTPs or passcodes—sessions clear only when clicking Logout.
​3. Admin Database Manager & Security
​6 Structured Management Tabs:
​1. Universities — Manage participating institutions, short codes, campus photos, and separate Male/Female passcodes.
​2. Guests_Teams — Manage participating teams, coaches, and member counts.
​3. Accommodation — Assign university-wide or team-specific rest and night-stay rooms segregated by gender.
​4. Meals — Publish breakfast, lunch, snacks, and dinner schedules with venues.
​5. Events_Schedule — Maintain the complete event itinerary and activity locations.
​6. Verified_Guests — View all verified guest registrations in real time and unlock or reset accounts if needed.
​Context-Aware Actions & Safe Deletion: Dynamic add buttons (+ Add New University, + Add New Team, etc.) adapt to the active tab, while risky bulk-delete actions are removed to prevent accidental data loss.
​Referential Integrity Rules:
​ON DELETE RESTRICT on Universities: Universities with active teams or accommodations are locked and cannot be deleted until dependent records are removed.
​ON DELETE CASCADE on Teams: Deleting a team removes only its team-specific accommodation (guest_id match) while keeping shared university-wide rooms (guest_id IS NULL) intact.
​4. Authorized Admin Access & Audit Logs
​Email + Password Admin Control: Admins can add new authorized admins inside Settings with an email and password; unauthorized emails are strictly rejected even if a password is entered.
​Live Last-Login & Permanent History: Every admin login updates their Last Login timestamp and appends a permanent record to admin_login_history.
​Self-Leave Option: An active admin can step down anytime using the Leave button, revoking their admin privileges while keeping all historical login audit logs preserved.
​🛠️ Tech Stack
​Frontend: HTML5, CSS3, JavaScript (Responsive Deep Emerald & Teal UI)
​Backend & Database: Firebase Realtime Database
​Email Verification: EmailJS (4-Digit OTP Dispatch)
​Hosting: Firebase Hosting
​🗄️ Database Entities Overview
​Universities: Stores uni_id, short_code, uni_name, campus image, and Male/Female passcodes.
​Guests_Teams: Stores registered teams, coaches, and member counts linked to uni_id.
​Accommodation: Stores building/room allocations filtered by uni_id, gender, and optional guest_id.
​Meals: Stores meal types, timings, and dining locations.
​Events_Schedule: Stores event sessions, dates, times, and venues.
​Verified_Guests: Stores OTP-verified guest profiles locked to their university and gender.
​Authorized_Admins: Stores authorized admin credentials, profile avatars, and last-login timestamps.
​Admin_Login_History: Stores permanent audit logs of all admin login timestamps.
​Getting Started
​1. Clone the repository from GitHub and open the project folder.
​2. Add your Firebase configuration keys and EmailJS credentials (VITE_EMAILJS_SERVICE_ID, VITE_EMAILJS_TEMPLATE_ID, VITE_EMAILJS_PUBLIC_KEY).
​3. Run the project on your local development server or deploy directly via Firebase Hosting (firebase deploy).
