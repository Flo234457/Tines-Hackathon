# Tines-Hackathon
Tines hackathon 2026

#PREDICTONS ON HOW WE DO:

Oisín: GOATED performance, GOATED interviews and we win the great ISE bakeoff
Luke: Claude code masterclass

## Project Brief

### Tines Key Info
We gotta suck up to tines to win. Ts might be useful it might not idk.

Founded in 2018 in Dublin.

Founded by two security engineers. Noticed repetitive work. Automating software engineering and security work.

2019 - first outside investment
2021 - valued at $300M. Opened Boston office
2022 - 150 people. 
2024 - AI integrated for the first time. More funding. Doubled evaluation
2025 - "Unicorn" status?

"Wild West" vibecoding. Security is important to Tines obviously. "How to let people build with AI without sacrificing security?"

3 Values:
- Simplicity
- Speed
- Soundness

## Susie's Notes please add to isses if you have something that needs doing

# EventSlop Documentation

Desc and features- Tracker for event payments
- admin page with payees, goal and how much raised, event settings
- accept online payments through Stripe? Revolut?
- accept cash payments through qr code form and verification from admin
- settings - set due date for payments, if refunds allowed idk
- refund option if event not funded fully, drop outs etc

came to me in a dream ()
- societies feature? when society/group you're in has a new event you get notified and can see it on user view page
- 

# Admin View

- List of payees, how much payed, full or not
- goal, how much raised (not including deposits)
- how much money received (including deposits and cash) and how much in account (full, deposits, and cash)
- qr for cash

### QR

- like Revolut qr - show code on admin's screen scanned by user
- user scans it and once user completes form, admin's screen goes to verification
- admin verifies the user actually paid the amount entered
- once confirmed info goes through like online payment
- if cancelled 

# User view

user dashboard
	account
			- info
			- settings
			- 
	your events
			- event name, organiser / group, date, status/amount paid

Per event / event dashboard
- list of payees? but not how much paid
- goal and how much raised

# Register/login(Web)

-  when filling out either payment form, need to have an account
- register with email, maybe sign in with google etc option
- email gets verified
- can go to user dashboard or continue registering for event

# Event registration

### stripe (online)

- accessed from general link sent to group chat, 

form
- first name
- last name
- email / phone (how they want to be notified about event status)
- payment - card information, amount (half of full amount or full amount)

### Cash (in-person)

- qr code shown on admin's screen, scanned by user

form
- first name
- last name
- email / phone (how they want to be notified about event status)
- amount payed
- continue 
- once continue is pressed, admin's screen goes to verification
- admin verifies the user actually paid the amount entered
- once verified, info goes through like online payment

# Issues

email to send verification
- supabase?
admin creating event


# Pitch

30 sec intro
- live demo with event, admin, attendee
- attendee pays, scans qr code, admin verifies, 
- show live update of goal and stuff
features 
- stripe online pa

luke run admin view
someone else is attendee on phone, scan qr sign in, it works , make no mistakes





