# Email.js Integration Guide

This guide will help you set up Email.js in your portfolio contact form.

## Step 1: Sign up for Email.js

1. Go to [https://www.emailjs.com/](https://www.emailjs.com/) and create an account
2. It's free for up to 200 emails per month

## Step 2: Create an Email Service

1. In your Email.js dashboard, connect an email service (like Gmail, Outlook, etc.)
2. Get the Service ID (e.g., 'gmail', 'default_service')

## Step 3: Create an Email Template

1. In your Email.js dashboard, create a template for your contact form
2. Use variables like `{{from_name}}`, `{{from_email}}`, and `{{message}}` in your template
3. Get the Template ID (e.g., 'template_abc123')

## Step 4: Get Your User ID (Public Key)

1. Find your User ID in your Email.js dashboard settings
2. It looks something like 'user_aBcDeFgHiJkLmNoPqR'

## Step 5: Update Your Code

Replace the placeholder values in your code with your actual Email.js credentials:

### In `assets/js/script.js`:

1. Replace `YOUR_SERVICE_ID` on **line 163** with your actual Service ID:
   ```javascript
   const serviceID = 'YOUR_SERVICE_ID'; // e.g., 'gmail'
   ```

2. Replace `YOUR_TEMPLATE_ID` on **line 164** with your actual Template ID:
   ```javascript
   const templateID = 'YOUR_TEMPLATE_ID'; // e.g., 'template_abc123'
   ```

3. Replace `YOUR_USER_ID` on **line 165** with your actual User ID (Public Key):
   ```javascript
   const userID = 'YOUR_USER_ID'; // Your Email.js public key
   ```

### In `index.html`:

1. Replace `YOUR_USER_ID` on **line 1163** with your actual User ID (Public Key):
   ```javascript
   emailjs.init("YOUR_USER_ID"); // Replace with your actual Email.js user ID (public key)
   ```

## Step 6: Test Your Contact Form

1. Fill out your contact form
2. Submit it
3. Check if you receive the email at your configured email address

If you encounter any issues, check the browser console for error messages.

## Email.js Template Example

When creating your Email.js template, you can use something like this:

```
Subject: New Contact Form Message from {{from_name}}

Name: {{from_name}}
Email: {{from_email}}

Message:
{{message}}
```

Make sure the variable names in your template match the property names in the `formData` object in your JavaScript code.