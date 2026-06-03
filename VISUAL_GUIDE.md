# 🐦 TweetApp - Visual Feature Guide

## User Flows & Page Navigation

### Anonymous User Flow
```
Start
  ↓
Landing Page (index.html)
  ├─→ Register Button → Registration Page
  │                     └─→ Create Account → Feed
  └─→ Login Button → Login Page
                     └─→ Enter Credentials → Feed
```

### Authenticated User Flow
```
Feed (tweet_list.html)
  ├─→ Click Tweet → Create Tweet (tweet_form.html)
  │               ├─→ Write Tweet → Submit → Feed
  │               └─→ Cancel → Feed
  │
  ├─→ Like Button → Like Tweet → Feed (updated count)
  │
  ├─→ Retweet Button → Retweet → Feed (updated count)
  │
  ├─→ Click Username → User Profile (profile.html)
  │                  ├─→ View Tweets
  │                  ├─→ Follow/Unfollow User
  │                  └─→ Back to Feed
  │
  ├─→ Click Own Username → My Profile
  │                       ├─→ Edit Profile Button → Edit Profile (edit_profile.html)
  │                       │                       ├─→ Update Bio
  │                       │                       ├─→ Upload Picture
  │                       │                       └─→ Save → Profile
  │                       │
  │                       ├─→ Three Dots on Tweet → Edit Tweet
  │                       │                       └─→ Update → Feed
  │                       │
  │                       └─→ Three Dots on Tweet → Delete Tweet
  │                                               → Confirm Delete
  │                                               → Feed (tweet removed)
  │
  └─→ Navbar → Admin Panel (for admins only)
```

---

## Page Breakdown

### 🏠 Landing Page (index.html)
**Route**: `/tweet/` (auto-redirect for logged-in users)
```
[TweetApp Logo]
  Welcome Title
  Description
  [Get Started] [Login]
  
Features Section:
  ✏️  Share Your Thoughts
  ❤️  Like & Retweet
  👥 Follow Friends
```

### 📝 Registration Page (register.html)
**Route**: `/tweet/register/`
```
Registration Form:
  ├─ Username (required)
  ├─ Email (required)
  ├─ First Name (optional)
  ├─ Last Name (optional)
  ├─ Password (required)
  ├─ Confirm Password (required)
  └─ [Sign Up] Button
  
Already have account? → Link to Login
```

### 🔓 Login Page (login.html)
**Route**: `/tweet/login/`
```
Login Form:
  ├─ Username (required)
  ├─ Password (required)
  └─ [Login] Button
  
Don't have account? → Link to Register
```

### 📱 Tweet Feed (tweet_list.html)
**Route**: `/tweet/feed/`
```
Navbar:
  [Logo] [Home] [Tweet] [Profile ▼] [Logout]

Main Feed:
  ┌─ Compose Box (if logged in)
  │  └─ [What's happening?!] → Click to create
  │
  ├─ Tweet Card 1
  │  ├─ Author Info: [Avatar] Name @username timestamp
  │  ├─ Tweet Text
  │  ├─ [Image] (if attached)
  │  ├─ Tweet Actions:
  │  │  ├─ [❤️ 5] Like count
  │  │  ├─ [🔄 3] Retweet count
  │  │  ├─ [💬 0] Reply count
  │  │  └─ [📤] Share
  │  └─ [⋯] Edit/Delete (if own tweet)
  │
  ├─ Tweet Card 2
  │  └─ (same structure)
  │
  └─ More tweets...

Sidebar (Desktop only):
  Trending:
    #Django (1,234 tweets)
    #Python (5,678 tweets)
    #WebDevelopment (2,345 tweets)
```

### ✍️ Create/Edit Tweet (tweet_form.html)
**Route**: `/tweet/create/` or `/tweet/<id>/edit/`
```
User Profile:
  [Avatar] Name (@username)

Tweet Composition:
  Textarea: [What's happening?!]
  Counter: [0/280] characters
  
Image Upload:
  [Choose File] - Optional
  
Actions:
  [Tweet] [Cancel]
```

### 👤 User Profile (profile.html)
**Route**: `/tweet/profile/<username>/`
```
Profile Header:
  [Cover Image - Gradient]
  [Avatar] Name
  @username
  [Follow/Following Button]
  
Profile Stats:
  📝 Tweets: 5
  👥 Followers: 120
  🔗 Following: 45
  
Bio: "User biography here"

User's Tweets:
  ├─ Tweet 1
  ├─ Tweet 2
  └─ Tweet 3...
```

### ⚙️ Edit Profile (edit_profile.html)
**Route**: `/tweet/profile/edit/`
```
Profile Picture:
  [Current Avatar] [Upload New]

Bio Editor:
  Textarea: [Current bio]
  Counter: [0/160] characters

Account Info (Read-only):
  Username: testuser1
  Email: user@example.com
  First Name: Test
  Last Name: User

Actions:
  [Save Changes] [Cancel]
```

### 🗑️ Delete Confirmation (tweet_confirm_delete.html)
**Route**: `/tweet/<id>/delete/`
```
⚠️  Delete Tweet?
"Are you sure? This cannot be undone."

Tweet Preview:
  [Tweet text and image]

Actions:
  [Yes, Delete Tweet] [Cancel]
```

### 🔐 Admin Dashboard (`/admin/`)
**Route**: `/admin/`
**Requires**: Admin/Superuser account

```
Admin Home:
  
Models:
  ├─ Tweets (List, Search, Filter, Edit, Delete)
  ├─ Users (List, Edit, Delete)
  ├─ UserProfiles (List, Edit)
  ├─ Likes (List, Filter by date)
  └─ Retweets (List, Filter by date)

Features:
  ✓ Search by username
  ✓ Filter by date
  ✓ Bulk actions
  ✓ Add/Edit/Delete
```

---

## 🎨 UI Components

### Navbar Component
```
┌─────────────────────────────────────────────┐
│ [Logo] TweetApp    [Home] [Tweet] [Profile▼]│
│                                    [Logout] │
└─────────────────────────────────────────────┘
```

### Tweet Card Component
```
┌─────────────────────────────┐
│ [Avatar] Name @username     │
│           time ago          │
├─────────────────────────────┤
│ Tweet text content here...  │
│ Can include multiple lines  │
├─────────────────────────────┤
│ [Image preview if attached] │
├─────────────────────────────┤
│ ❤️ 25    🔄 10    💬 5   📤  │
└─────────────────────────────┘
```

### Form Component
```
┌──────────────────────────┐
│ Label                    │
│ [Input Field          ] │
│ <small error message>    │
└──────────────────────────┘
```

### Action Button
```
┌─────────────────┐
│ [Icon] Label    │
└─────────────────┘
```

---

## 🔄 Data Flow Diagram

```
User Action → View Function → Database Query → Update Model → Re-render Template → Browser Display

Example Tweet Creation:
  User Types & Submits
    ↓
  tweet_create() view
    ↓
  TweetForm validates
    ↓
  Tweet.objects.create()
    ↓
  Save to Database
    ↓
  Redirect to Feed
    ↓
  tweet_list() renders
    ↓
  Fetches all tweets
    ↓
  Template renders HTML
    ↓
  Browser shows new tweet
```

---

## 📊 Database Schema (Simplified)

```
┌─────────────────┐
│    User         │
├─────────────────┤
│ id (PK)         │
│ username        │
│ email           │
│ password_hash   │
└────────┬────────┘
         │
         ├─────────────────┐
         │                 │
    (1:M)         (1:M)  (1:1)
         │                 │
         ↓                 ↓
    ┌─────────┐    ┌──────────────┐
    │  Tweet  │    │  UserProfile │
    ├─────────┤    ├──────────────┤
    │ id (PK) │    │ id (PK)      │
    │ user_id │    │ user_id (FK) │
    │ text    │    │ bio          │
    │ photo   │    │ picture      │
    │ created │    └──────────────┘
    └────┬────┘
         │
    (1:M)|
         ├────────────┬────────────┐
         │            │            │
         ↓            ↓            ↓
    ┌────────┐   ┌─────────┐  ┌─────────┐
    │  Like  │   │ Retweet │  │ Follow  │
    ├────────┤   ├─────────┤  ├─────────┤
    │ id     │   │ id      │  │ user    │
    │ user   │   │ user    │  │ follower│
    │ tweet  │   │ tweet   │  └─────────┘
    └────────┘   └─────────┘
```

---

## 🎯 Feature Map

```
TweetApp
│
├─ Authentication
│  ├─ Register
│  ├─ Login
│  └─ Logout
│
├─ Tweets
│  ├─ Create
│  ├─ Read (Feed)
│  ├─ Update (Edit)
│  └─ Delete
│
├─ Interactions
│  ├─ Like/Unlike
│  ├─ Retweet/Unretweet
│  └─ Follow/Unfollow
│
├─ Profiles
│  ├─ View Profile
│  ├─ Edit Profile
│  ├─ Upload Picture
│  └─ Set Bio
│
├─ Media
│  ├─ Tweet Images
│  └─ Profile Pictures
│
└─ Admin
   ├─ Manage Tweets
   ├─ Manage Users
   ├─ Manage Likes
   ├─ Manage Retweets
   └─ Manage Profiles
```

---

## 🌐 URL Map

```
/tweet/                    → Landing Page (redirects to feed if logged in)
/tweet/register/           → Registration
/tweet/login/              → Login
/tweet/logout/             → Logout

/tweet/feed/               → Main Tweet Feed
/tweet/create/             → Create Tweet
/tweet/<id>/edit/          → Edit Tweet
/tweet/<id>/delete/        → Delete Tweet
/tweet/<id>/like/          → Like Tweet
/tweet/<id>/retweet/       → Retweet Tweet

/tweet/profile/<username>/ → View User Profile
/tweet/profile/edit/       → Edit Profile
/tweet/follow/<username>/  → Follow/Unfollow User

/admin/                    → Admin Panel
```

---

## 🎬 Animation & Interactions

### Like Button Animation
```
Before Click:  [❤️  5]
               ↓
During Click:  [Animation]
               ↓
After Click:   [❤️❤️ 6]  ← Filled red, count increased
```

### Hover Effects
```
Tweet Card:    Regular → Hover → Slight lift + Shadow
Buttons:       Normal → Hover → Color change + Scale
Links:         Normal → Hover → Underline + Color change
```

### Form Interactions
```
Text Input:    Normal → Focus → Blue border + Shadow
               ↓
Character Count: Updates in real-time as user types
               ↓
Tweet Button:  Enabled → Disabled (on validation error)
```

---

## 💾 Form Flows

### Registration Flow
```
Empty Form
  ↓
User Fills Fields
  ↓
Click Sign Up
  ↓
Validation Check
  ├─→ Error? → Show Error Message → Edit Fields → Re-submit
  └─→ Valid? → Create User → Create Profile → Login → Feed
```

### Tweet Creation Flow
```
Empty Form
  ↓
User Types Tweet
  ↓
Character Counter Updates (0-280)
  ↓
Can Add Image (Optional)
  ↓
Click Tweet
  ↓
Validation
  ├─→ Empty? → Error Message
  └─→ Valid? → Create → Feed
```

---

## 🔐 Permission & Access Control

```
Anonymous Users Can:
  ✓ View landing page
  ✓ Access register page
  ✓ Access login page
  ✗ Create tweets
  ✗ View feed
  ✗ Like tweets
  ✗ View profiles (redirect to login)

Authenticated Users Can:
  ✓ Create tweets
  ✓ Edit own tweets
  ✓ Delete own tweets
  ✓ Like other users' tweets
  ✓ Retweet other users' tweets
  ✓ View all profiles
  ✓ Edit own profile
  ✓ Follow/Unfollow users
  ✗ Edit other users' tweets
  ✗ Delete other users' tweets
  ✗ Access admin panel

Admin Users Can:
  ✓ Everything authenticated users can
  ✓ Access admin panel
  ✓ Manage all users
  ✓ Manage all tweets
  ✓ Manage all interactions
```

---

## 📱 Responsive Breakpoints

```
Desktop (1200px+)
├─ Navbar: Full with all links
├─ Sidebar: Visible on right
└─ Content: 2-column layout

Tablet (768px - 1199px)
├─ Navbar: Hamburger menu
├─ Sidebar: Hidden
└─ Content: Full width with padding

Mobile (< 768px)
├─ Navbar: Hamburger menu
├─ Sidebar: Hidden
├─ Content: Full width, stacked
└─ Touch-friendly buttons
```

---

## ✅ Everything Included!

This visual guide shows you:
- ✅ All pages and their layouts
- ✅ How users navigate through the app
- ✅ Data structure and relationships
- ✅ All features and interactions
- ✅ Admin interface
- ✅ Responsive design
- ✅ Permission system

**Your complete Django Tweet App is ready! 🚀**
