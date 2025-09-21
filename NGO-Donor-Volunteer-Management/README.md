# NGO Donor & Volunteer Management System

A Salesforce-based project to help NGOs manage donors, donations, volunteers, and events with automation, transparency, and efficiency.

## 🚀 Features
- **Donation Tracking**: One-time & recurring (Money, Food, Clothes, etc.)
- **Volunteer Management**: Registration, skills, scheduling, participation feedback
- **Event Management**: Event creation with date, location, description
- **Automated Emails & Flows**: Thank-you mails, reminders, birthday/occasion greetings, volunteer acknowledgments
- **Reports & Dashboards**: Top donors, donations by occasion, volunteer participation, real-time monitoring

## 🛠 Tech Stack
- **Platform**: Salesforce CRM (Developer Org)
- **Tools**: Custom Objects, Record Types, Flows, Validation Rules, Email Templates, Reports & Dashboards

## 📌 Modules & Objects
| Module       | Custom Object | Key Fields/Relationships |
|--------------|---------------|---------------------------|
| Donations    | Donation__c   | Donor Info, Type, Amount, Occasion, Related Event |
| Volunteers   | Volunteer__c  | Name, Skills, Availability, Event |
| Events       | Event__c      | Name, Date, Location, Description |

## 🔑 User Roles
- **NGO Admin** → Full access
- **Donor Manager** → Donations & Events
- **Volunteer Coordinator** → Volunteers & Events

## ✅ Validation Rules
- Donation amount > 0 if type = “Money”
- Email must contain `@`
- Phone = 10 digits
- Occasion Date required if Occasion ≠ “None”

## ⚡ Automation (Flows)
- **Send Thank-You Email** → On donation creation
- **Occasion & Monthly Reminder Flow** → Scheduled
- **Volunteer Follow-up Flow** → On volunteer creation

## 📊 Reports & Dashboards
- **Top Donors (Table)**
- **Donations by Occasion (Bar/Donut)**
- **Volunteers per Event (Donut/Bar)**

## 🧪 Testing Results
- Email alerts triggered correctly
- Validation rules worked
- Flows tested with sample records
- Layouts/record types switched properly

## 🔄 Recent Update
- Added **Next Expected Donation Date** formula field
- Updated **Monthly Reminder Flow** with new condition

## 📦 Deployment
- Developed in Salesforce Developer Org
- No external integrations used
- Version 1.0 released (July 2025)

## 🌟 Future Enhancements
- Online Payment Integration (Stripe/Razorpay)
- Mobile-friendly UI (LWC/Salesforce Mobile App)
- AI-based Donor Insights (Einstein AI)
- Smart Volunteer Matching (based on skills & availability)
