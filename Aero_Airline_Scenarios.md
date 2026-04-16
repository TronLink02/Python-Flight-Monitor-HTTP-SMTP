# Scenario 1: Aircraft activities

You are working for Aero Airlines, an airline operating in South Africa and linking different cities. You are in charges of monitoring the airplane system focusing on Air traffic control and airline operations center using ADS-B, radar, and satellite systems.

The ground tracked activities include:

Tracked Activities on the Ground:

1. Pre-Departure (at the Gate):

- Aircraft status: Ground crew updates the maintenance log via electronic systems.

- Passenger boarding: Count and verification logged into the airline’s database.

- Fueling and catering: Automated IoT systems on refueling trucks log the amount delivered.

- Door closure and pushback time: Timestamped and tracked in real-time.

2. In-Flight Events:

- Autopilot status: Logged internally by the airline’s onboard flight data monitoring (FDM).

- Cabin pressure: Monitored and transmitted periodically to ground-based maintenance platforms.

- Wi-Fi usage: Logged for service quality tracking.
## Client Request:
- Create HTTP server system that reads a file containing Pre-Departure information and sends them as JSON response to any HTTP client.
- Create a client application that connects to the server and reads the Pre-Departure information.
- Create an application for staff at the gate to update different Pre-Departure information using the HTTP request between the Application and the Server.
- Create a client application that connects to the server and reads the In-Flight Events information.
- Create an application to update the In-Flight Events every 5 seconds. 

# Scenario 2: Email activities

You are a junior network programmer working at Eduvos Solutions, an IT services company that manages internal helpdesk requests via email. The helpdesk inbox is hosted on the company's IMAP-compatible mail server: imap.eduvos.com.
Recently, the support team has been overwhelmed by the volume of unread emails. Your manager has asked you to create a lightweight, Python-based scripts to automatically fetch and process the latest unread helpdesk requests.

Here are the operational requirements:

1. Security and Privacy:
   Since credentials are sensitive, the script must avoid hardcoding passwords. It should prompt the user securely at runtime.

2. Email Retrieval:
   The script should:
   - Connect to the IMAP server using SSL.
   - Log in using the provided support email account.
   - Access the INBOX and retrieve up to the five most recent unread emails.
   - Display the subject and plain-text body of each email.
   - Automatically mark those emails as read to prevent reprocessing.

3. Character Encoding and Structure:
   The helpdesk receives emails from clients worldwide, often in different character sets and encodings. The script must handle non-ASCII subjects and extract the plain-text body, even from multipart emails.

4. Future Extensions (for later assignments):
   Your solution should be modular enough to later support features like:
   - Saving emails to a database.
   - Responding automatically via SMTP.
   - Downloading attachments.
## Client Request:
- Connect to an SMTP server using smtplib and send an email
- Connect to a POP3 server using poplib, list and retrieve email subjects, and delete an email.
- Connect to an IMAP server using imaplib, list the subjects of unread emails, and mark them as read.

# Scenario 3: Network communication in aviation

Effective communication in aviation ensures safe and efficient flight operations by facilitating real-time information exchange between pilots, air traffic controllers, and other personnel. This exchange includes sharing crucial details about weather, flight paths, clearances, and potential hazards, leading to reduced risks and improved operational efficiency. 
## Client Request:
Write a program that checks the information of the in-Flight events and if the information are not in the specified safety margin, the server must send an email to alert the monitoring service that about the specs of the modem. 
 
