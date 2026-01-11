# EmailJS Setup Instructions

## Quick Setup Guide

The contact form on `contact.html` is now configured to use EmailJS to send emails to **extram129@gmail.com**.

### Step 1: Create EmailJS Account
1. Go to https://www.emailjs.com/
2. Sign up for a free account (200 emails/month free)

### Step 2: Add Email Service
1. Go to **Email Services** in the dashboard
2. Click **Add New Service**
3. Choose your email provider (Gmail recommended)
4. Follow the connection steps
5. **Copy your Service ID** (e.g., `service_xxxxx`)

### Step 3: Create Email Template
1. Go to **Email Templates** in the dashboard
2. Click **Create New Template**
3. Use this template structure:

**Subject:**
```
New Contact Form Submission: {{subject}}
```

**Content:**
```
You have received a new message from the Bugembe Islamic Institute contact form.

From: {{from_name}}
Email: {{from_email}}
Subject: {{subject}}

Message:
{{message}}

---
Reply to: {{reply_to}}
```

4. **Copy your Template ID** (e.g., `template_xxxxx`)

### Step 4: Get Public Key
1. Go to **Account** → **General**
2. Find **Public Key** in the API Keys section
3. **Copy your Public Key** (e.g., `xxxxxxxxxxxxx`)

### Step 5: Update contact.html
Open `contact.html` and replace these three placeholders:

1. **Line ~368**: Replace `YOUR_PUBLIC_KEY` with your EmailJS Public Key
2. **Line ~402**: Replace `YOUR_SERVICE_ID` with your Service ID
3. **Line ~402**: Replace `YOUR_TEMPLATE_ID` with your Template ID

### Step 6: Configure Template Variables
Make sure your EmailJS template includes these variables:
- `{{to_email}}` - Will be set to extram129@gmail.com
- `{{to_name}}` - Recipient name
- `{{from_name}}` - Sender's name from form
- `{{from_email}}` - Sender's email from form
- `{{subject}}` - Email subject from form
- `{{message}}` - Message content from form
- `{{reply_to}}` - Reply-to email (same as from_email)

### Testing
1. Open `contact.html` in your browser
2. Fill out the contact form
3. Submit the form
4. Check extram129@gmail.com for the email

### Troubleshooting
- Check browser console (F12) for any errors
- Verify all three IDs are correctly replaced
- Make sure your EmailJS service is connected and active
- Check EmailJS dashboard for sending logs

---

**Note:** All emails will be sent to **extram129@gmail.com** as configured in the code.
