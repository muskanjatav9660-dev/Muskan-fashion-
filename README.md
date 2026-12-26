
# 🌸 Muskan Fashion

A premium, mobile-friendly fashion website powered by Firebase.

## ✨ Features

- Premium fashion website design
- Responsive mobile-friendly layout
- Product name, price and description
- Product image URLs
- Affiliate shopping links
- Firebase Firestore database
- Firebase Authentication for Admin Login
- Admin Panel to add and delete products
- Firebase Analytics for website traffic reports
- Firestore security rules

## 🛠️ Technologies

- HTML5
- CSS3
- JavaScript
- Firebase Authentication
- Firebase Firestore
- Firebase Analytics
- Firebase Hosting

## 📁 Project Structure

```text
muskan-fashion/
├── public/
│   ├── index.html
│   └── admin.html
├── firestore.rules
└── README.md
```

## 🔥 Firebase Configuration

Firebase Project ID:

`muskan-fashion-9000c`

1. Open https://console.firebase.google.com/
2. Select your Firebase project.
3. Create a Firestore Database.
4. Enable Email/Password in Authentication.
5. Create your admin account.
6. Publish the rules from `firestore.rules`.
7. Create an `admins` collection in Firestore.
8. Use your admin user's UID as the document ID.

## 🚀 Deploy to Firebase Hosting

Install Node.js and Firebase CLI.

```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy --only hosting
```

Select `public` as the hosting directory when prompted.

Your live website URL will appear after deployment.

## 🛍️ Add Products

1. Open your website's `/admin.html` page.
2. Sign in using your authorized admin account.
3. Enter the product name and price.
4. Add a direct HTTPS product image URL.
5. Add the affiliate or shopping URL.
6. Enter a short description.
7. Click **Save Product**.

Products will appear on the main website.

## 📊 Website Analytics

Open Firebase Console and navigate to:

**Analytics → Reports**

Analytics data may take time to appear. Visitor reports are not necessarily real-time or an exact count of unique people.

## 🔐 Security

- Use Firebase Authentication for admin access.
- Configure Firestore Security Rules correctly.
- Only authorize trusted admin UIDs.
- Never share your admin password.
- Do not allow public writes to the products collection.
- Review Firebase usage and billing settings regularly.

## ❤️ About

**Muskan Fashion — Your Style, Your Story.**

© Muskan Fashion. All rights reserved.
