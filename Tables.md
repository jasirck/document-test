<!-- ## Table Structure

roles :- id#, name (NN + U)
login :- id#, username (NN + U), password_hash (NN), is_active, role_id (NN + FK => roles)
countries :- id#, name (NN + U)
states :- id#, name (NN), country_id (NN + FK => countries) => U (name + country_id)
place :- id#, name (NN), state_id (NN + FK => states)
area :- id#,name (NN), zip_code (NN), place_id (NN + FK => place)
user_details :- id#, login_id (NN + FK => login), first_name, middle_name, last_name, contact_1, contact_2, email (U), address, area_id (NN + FK => area)

## --------------------------------------------

investments :- id#, capital_amount, investment_period, investment_date, status, login_id (NN + FK => login), staff_id (NN + FK => login)
[NB:- is_completed -> Active, Completed, and All for filtering]

investment_history :- id#, change_in_capital_amount, change_date, investment_id (NN + FK => investment), staff_id (NN + FK => login), description
[login_id -> staff who done transaction]

files: - id#, name (NN), type (NN), size (NN)

documents:- id#, name, category, date, last_viewed, investment_id (NN + FK => investment), file_id (NN + FK => files)
[category -> Account Changes (redemptions-withdrawel), Reports (investor report), Offering materials(product update, data center presentation)]

chat :- id#, sender_id, recipient_id, message, timestamp, status

Keywords:-
contributions, redemptions, distributions, equity balance
cashflow



activity :- id#, login_id, action, activity_msg, date_time
 -->







 # Table Structure

---

## roles
- id#  
- name (NN + U)

---

## login
- id#  
- username (NN + U)  
- password_hash (NN)  
- is_active  
- role_id (NN + FK => roles)

---

## countries
- id#  
- name (NN + U)

---

## states
- id#  
- name (NN)  
- country_id (NN + FK => countries)  
- U (name + country_id)

---

## places
- id#  
- name (NN)  
- state_id (NN + FK => states)

---

## areas
- id#  
- name (NN)  
- zip_code (NN + U)  
- place_id (NN + FK => places)

---

## zips
- id#  
- zip_code (NN)  
- place (optional)  
- state_id (NN + FK => states)  
- U (zip_code + state_id)

---

## user_details
- id#  
- login_id (NN + U + FK => login)  
- first_name  
- middle_name  
- last_name  
- contact_1  
- contact_2  
- email (U)  
- address  
- area_id (NN + FK => areas)  
- photo_id (FK => files)

---

## investments
- id#  
- name (NN, default="Unnamed Investment")  
- capital_amount (NN)  
- investment_period (NN)  
- investment_date (NN, default=now)  
- status (NN) {Inactive, Active, Completed}  
- login_id (NN + FK => login)  [Investor]  
- staff_id (NN + FK => login)  [Staff]

---

## investment_history
- id#  
- change_in_capital_amount (NN)  
- change_date (NN, default=now)  
- description  
- investment_id (NN + FK => investments)  
- staff_id (NN + FK => login)  


---

## files
- id#  
- name (NN)  
- type (NN)  
- size (NN)

---

## documents
- id#  
- name (NN)  
- category (NN) {Account Changes, Reports, Offering Materials}  
- type (NN) {Investment, Tax}  
- document_date (NN)  
- last_viewed  
- account (NN + FK => login)  
- investment_id (FK => investments, nullable)  
- file_id (NN + FK => files)

---

## chats
- id#  
- sender_id (NN + FK => login)  
- recipient_id (FK => login, nullable)  
- message (NN)  
- timestamp (default=now)  
- status (default="sent")

---

## activity
- id#  
- login_id (NN + FK => login)  
- action  
- activity_msg  
- date_time
