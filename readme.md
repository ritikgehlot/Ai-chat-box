📞 Crescent Family Dental AI Receptionist (n8n Workflow)
✅ Overview

This project implements an AI-powered virtual receptionist for Crescent Family Dental, built using n8n. The AI bot acts as Emily, a polite and professional receptionist who:

Greets callers and handles conversations.

Collects patient details (first name, last name, phone, email).

Confirms each detail immediately and again at the end.

Handles appointment booking within specific time slots.

Manages insurance verification from an accepted list.

Answers general questions from the knowledge base (hours, address, services, etc.).

Provides polite fallback responses for unknown questions.

🛠 Features

✔ Natural Conversation Flow: Emily greets warmly and guides the caller.
✔ Step-by-Step Data Collection:

Confirms each detail after input (name spelling, phone digits, email spelling).

Provides final confirmation of all details before booking.
✔ Appointment Management:

Only books during 10:00 AM–2:00 PM and 4:00 PM–8:00 PM.

Suggests next available slots if requested time is unavailable.
✔ Insurance Handling:

Confirms accepted providers.

Handles cases where the provider is not in-network.
✔ Knowledge Base Support:

Hours, address, phone, email, website, services.
✔ Fallback:

For unknown queries:
“I don’t have that information at the moment, but our team will get back to you shortly.”
✔ Polite Closing:

Ends every call with:
“Thanks again for calling Crescent Family Dental. Take care!”

📂 Files in this Repository

workflow.json → The n8n workflow definition file.

README.md → This documentation.

⚙️ How It Works

The n8n workflow consists of:

Webhook Node – Entry point for incoming calls or requests.

LLM Node (AI Model) – Handles the natural language conversation logic for Emily.

Function Nodes – Validates and formats user details (name, phone, email).

Switch/IF Nodes – Implements conditional logic for:

Insurance provider verification.

Appointment slot availability.

Database/Storage Nodes (optional) – Stores booking details.

HTTP/Email Nodes – Sends appointment confirmation email to the client.

▶️ How to Use

Import the Workflow:

In n8n, go to Settings → Workflows → Import.

Upload workflow.json.

Set Environment Variables:

API Keys (if using OpenAI or other LLM providers).

Activate Workflow.

Test using Webhook URL or connect to your telephony/chatbot integration.

✅ Appointment Rules

Available slots:

10:00 AM–2:00 PM and 4:00 PM–8:00 PM.

No bookings between 2:00 PM–4:00 PM.

Sunday closed.

📚 Knowledge Base

Hours: Monday–Saturday 10:00 AM–8:00 PM.

Address: Saradarapur C-road, Jodhpur, Rajasthan, India.

Phone: 8290898664.

Website: crescentfamilydental.com
.

Email: gehlotritik2007@gmail.com
.

Services: Check-ups, cleanings, fillings, whitening, veneers, braces/Invisalign, implants, root canals, extractions, pediatric dentistry.

✅ Example Flow

Emily: “Thank you for calling Crescent Family Dental, this is Emily. How can I help you today?”

Caller: “I’d like to book an appointment.”

Emily collects details one by one and confirms after each:

“Your first name is John, spelled correctly?”

“Your phone number is 9876543210, correct?”

At the end:

“Let me confirm: John Smith, phone 9876543210, email john@gmail.com
, appointment on 2nd Sept at 4 PM, insurance: Star Health. Is that correct?”

Emily books and sends confirmation.

🏆 Why This Project?

Demonstrates AI + automation for real-world customer service.

Fully implemented with n8n for no-code workflow orchestration.

Combines LLM intelligence with business logic (appointments, insurance, FAQs).

👨‍💻 Author

Your Name – ritik
team name - robominds