### SKILLORA — README

Website setup guide

### 1\. Website overview

SKILLORA is a responsive online course website with a simple enrolment and payment flow.

Payment journey:

* Select a course.

* Review course details and amount.

* Scan QR code or pay using UPI.

* Enter your name and UTR number.

* Submit payment details through WhatsApp.

### 2\. Course pricing

| Course                    | Price   |
| ------------------------- | ------- |
| Personal Branding         | ₹599    |
| Soft Skill Mastery        | ₹1,299  |
| Digital Marketing Mastery | ₹2,359  |
| Online Marketing Mastery  | ₹4,130  |
| Finance Mastery           | ₹8,260  |
| Data Science              | ₹11,800 |
| AI Digital Mastery        | ₹16,599 |

### 3\. Contact details

* WhatsApp: +91 9083946648

* Email: sohamwebstudio@gmail.com

* UPI ID: `9083946648@fam`

* Location: Kolkata, West Bengal – 700001, India

### 4\. Add your QR code

Open `index.html` and find:

```javascript
const QR_IMAGE = "";
```

Add your QR image path:

```javascript
const QR_IMAGE = "images/payment-qr.png";
```

Then upload your QR image inside the `images` folder.

### 5\. Update payment details

Find these settings in JavaScript:

```javascript
const UPI_ID = "9083946648@fam";
const WHATSAPP_NUMBER = "919083946648";
```

Change them if your payment or WhatsApp details change.

### 6\. How to publish

* Save the website as `index.html`.

* Upload it to your GitHub repository.

* Enable GitHub Pages in repository Settings.

* Open your published website and test every course's payment journey.

### 7\. Important notes

* UPI payment availability depends on the visitor's device and installed payment apps.

* UTR submission through WhatsApp does not automatically verify payment.

* Verify the transaction before confirming enrolment.

* Course availability is through Skillmyze.

Recommended: Test the full payment flow on an Android phone before sharing the website with customers.
