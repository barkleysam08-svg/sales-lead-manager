# Sales Lead Manager CRM

A mobile-first Progressive Web App (PWA) for managing sales leads, pipelines, and approvals with **Google Sheets integration**. Install on Android and iPhone—data syncs to your Google Sheet.

## 🎯 Features

- **📱 Mobile-First PWA**: Install on Android and iPhone like a native app
- **👥 Role-Based Access**: Admin, Finance Manager, Sales Employee
- **🏢 Multi-Company Support**: Manage 5 companies in one app
- **📊 Lead Pipeline**: Track leads across Cold → Warm → Hot stages
- **✅ Approval Workflows**: Admin approves users, Finance approves sales
- **📈 Dashboard**: Real-time metrics and analytics
- **💾 Google Sheets Sync**: All data automatically syncs to your Google Sheet
- **📴 Offline Support**: App works offline; syncs when online

## 🚀 Quick Start

### 1. Open the App
- **Browser**: Open `index.html` in any modern browser
- **Android**: Open in Chrome → Menu (⋮) → "Install app"
- **iPhone**: Open in Safari → Share (↗) → "Add to Home Screen"

### 2. Create Your First Account
1. Fill in email, name, and select your role
2. For **Admin**: You'll get instant access
3. For **Finance/Sales**: Wait for Admin approval (another Admin user must approve)

### 3. Set Up Google Sheets Sync

#### Step A: Create a Google Sheet
1. Go to [Google Sheets](https://sheets.google.com)
2. Create a new sheet (name it anything, e.g., "Sales CRM Data")
3. Copy the Sheet ID from the URL: `docs.google.com/spreadsheets/d/**{SHEET_ID}**/edit`

#### Step B: Deploy Apps Script
1. Open your Google Sheet
2. Click **Tools** → **Script Editor**
3. Clear the default code and paste the content from `google-apps-script.gs`
4. Replace `'YOUR_SHEET_ID_HERE'` with your actual Sheet ID (line 4)
5. Click **Save**
6. Click **Deploy** (top right) → **New Deployment**
7. Select **Type**: "Web App"
8. **Execute as**: Your email
9. **Who has access**: "Anyone"
10. Click **Deploy**
11. Copy the generated URL (e.g., `https://script.google.com/macros/d/...`)

#### Step C: Link Your App
1. In the Sales CRM app, go to **Admin** tab (Admin users only)
2. Paste the Script URL into "Google Sheet URL" field
3. Click **Update URL**
4. Click **Sync Now** to test

✅ **Done!** All leads, sales, and user data now sync to your Google Sheet automatically.

## 📊 Data Structure

### Users Sheet
- Email, Name, Role (Admin/Finance Manager/Sales Employee)
- Status (Pending/Approved/Rejected)
- Approval timestamps

### Leads Sheet
- Lead name, company, email, phone
- Stage (Cold/Warm/Hot/Closed)
- Notes, created by, created date

### Sales Sheet
- Lead name, amount, description
- Company, status (Pending/Approved/Rejected)
- Submitted by, submitted date, approved by

### Companies
- 5 pre-loaded companies (Tech, Finance, Retail, Healthcare, Energy)
- Switch between companies using dropdown

## 🔐 Roles & Permissions

| Feature | Admin | Finance Manager | Sales Employee |
|---------|-------|-----------------|-----------------|
| Add Leads | ✅ | ✅ | ✅ |
| Record Sales | ✅ | ✅ | ✅ |
| Approve Users | ✅ | ❌ | ❌ |
| Approve Sales | ✅ | ✅ | ❌ |
| View Dashboard | ✅ | ✅ | ✅ |
| Admin Panel | ✅ | ❌ | ❌ |
| Export Data | ✅ | ❌ | ❌ |

## 💾 Data Storage

- **Local**: All data saved in browser's localStorage (offline-first)
- **Google Sheets**: Syncs via Apps Script when connected
- **Export**: Download as JSON or CSV from Admin panel

## 🔄 Offline & Sync

- App works completely offline
- All changes stored locally
- **Sync Now** button sends all data to Google Sheets
- Service Worker caches app for offline access

## 📱 Installation Instructions

### Android (Chrome)
1. Open `index.html` in Chrome
2. Tap menu (⋮) → "Install app"
3. Tap "Install"
4. App appears on home screen

### iPhone (Safari)
1. Open `index.html` in Safari
2. Tap Share (↗) → "Add to Home Screen"
3. Tap "Add"
4. App appears on home screen

### Desktop (Chromium browsers)
1. Open `index.html`
2. Click install icon in address bar (looks like ⊞ or ↓)
3. App runs in app window

## 📁 Files

- `index.html` - Main app UI (mobile-first, responsive)
- `app.js` - Core CRM logic (leads, sales, approvals, sync)
- `manifest.json` - PWA configuration (installable app)
- `sw.js` - Service Worker (offline support, caching)
- `google-apps-script.gs` - Backend (Google Sheets sync)
- `README.md` - This file

## 🛠️ Customization

### Add More Companies
Edit `app.js` line ~45:
```javascript
this.companies = [
  { id: 1, name: 'Your Company', industry: 'Your Industry' },
  // Add more here
];
```

### Change Colors
Edit `index.html` CSS (line ~30):
```css
.header {
  background: linear-gradient(135deg, #YourColor 0%, #YourColor2 100%);
}
```

### Add Custom Fields
Edit `google-apps-script.gs` headers and `app.js` form fields

## 🚨 Troubleshooting

### Data Not Syncing to Google Sheets?
- ✅ Check Script URL is correct (paste it in Admin panel)
- ✅ Check Google Sheet ID is correct in Apps Script
- ✅ Make sure Apps Script is deployed as "Anyone" access
- ✅ Check browser console (F12) for errors

### App Not Installing?
- ✅ Use Chrome/Edge on Android
- ✅ Use Safari on iPhone
- ✅ Make sure you're accessing via HTTPS (or localhost for testing)

### Lost Data?
- ✅ Data is in browser localStorage
- ✅ Clear browser cache = data lost (use Google Sheets backup!)
- ✅ Export regularly: Admin → Export JSON/CSV

### Offline Mode Not Working?
- ✅ Close and reopen app
- ✅ Service Worker registers on second load
- ✅ Check browser supports Service Workers (all modern browsers)

## 🔐 Security Notes

- This is a **prototype/MVP**—not production-ready
- Passwords are NOT implemented (use email-based login only)
- Deploy Google Apps Script securely
- Emails stored in plaintext in browser
- For production: add authentication, encryption, backend server

## 📝 License

Use freely for your sales team. No license restrictions.

## 🤝 Support

Issues? Check:
1. Browser console (F12 → Console tab)
2. Google Apps Script execution logs (Apps Script → Executions)
3. Make sure your Google Sheet exists and Sheet ID is correct

---

**Built with ❤️ for mobile-first sales teams**
