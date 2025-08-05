This page explains the intentions behind key product and technical decisions made during the development of the Anonymous Salary Tool. 
***
## 🎯 What I Wanted to Achieve
* Create a lightweight and ethical solution to allow two people to share their salary expectations transparently.
* Ensure both sides could enter data independently, without influencing each other or revealing their input too early.
* Keep the system frictionless, stateless where possible, and privacy-first — with no sensitive data stored.

## 🔍 Nuances I Considered
### Avoid Session Duplication
To prevent multiple sessions for the same link or users losing access:
* When a user joins, their participation is marked (true).
* However, refreshing the page used to break the session (because the state was lost).
* To fix this, I generated a UUID on join and stored it in localStorage and in DB.
* This way, even if the user refreshes or closes and reopens the tab, their presence is retained and correctly identified.

### Only Two People Can Join a Session
* Designed logic to ensure exactly two participants.
* After both join, no third participant is allowed.
* Logic respects the UUID so that refreshing or rejoining doesn’t create duplication.

### Privacy-First Architecture
* No unnecessary data is stored — no emails, names, IPs, or device info.
* Salaries are stored only after submission and revealed only when both parties submit.

### Salaries Reveal Only on 2/2 Completion
* The app only reveals the values once both parties submit.
* Prevents bias from seeing the other person’s input before submitting your own.

### Real-Time Participants Count Using Polling
I implemented polling to check the count of participants (2/2 logic).
To avoid overwhelming the database with requests:
* Added throttling logic
* Limited request frequency and added retry/backoff logic

### Optimized Database Calls
* Refined logic to reduce unnecessary calls (e.g., not polling after reveal, debounced updates).
* Data is retrieved or written only when necessary.

### Token Management
* Stored sensitive token logic in a separate file for better modularity and security hygiene.

### Asynchronous Collaboration
* The app is built so two people can act independently without needing to be online at the same moment.

### Race Conditions and Partial State
Added logic to ensure:
* No duplicate entries
* No premature data reveals
* Safe refreshes using UUID + localStorage

### Firebase db
I initially built the app using Airtable as the database, but due to the polling mechanism, I quickly hit the free API call limit — so I replaced Airtable with Firebase

### Modular Code Structure

### Responsive Layout for Mobile
