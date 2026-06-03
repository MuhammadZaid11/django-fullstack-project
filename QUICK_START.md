# TweetApp - Quick Start Guide

## 🚀 Get Started in 5 Minutes

### Prerequisites
- Python 3.8+ installed
- Git installed (optional)

### Step-by-Step Setup

#### 1. Open Terminal/Command Prompt
Navigate to the project directory:
```bash
cd E:\Importandata\project\Build_a_full_stack_project_in_Django
```

#### 2. Activate Virtual Environment
```bash
.\.venv\Scripts\activate
```

#### 3. Install Dependencies (if not done)
```bash
pip install -r requirement.txt
```

#### 4. Navigate to Django Project
```bash
cd fullstack_project
```

#### 5. Run Migrations (One-time setup)
```bash
python manage.py migrate
```

#### 6. Create Admin Account (First time only)
```bash
python manage.py createsuperuser
```
You'll be prompted to enter:
- Username: `admin`
- Email: `admin@example.com`
- Password: `admin123`

#### 7. Start the Server
```bash
python manage.py runserver
```

You should see:
```
Starting development server at http://127.0.0.1:8000/
```

#### 8. Open in Browser
Open: **http://localhost:8000/tweet/feed/**

---

## 📝 First Time Usage

### Create Your Account
1. Click **"Register"** in the navbar
2. Fill in the registration form
3. Click **"Sign Up"**
4. You'll be logged in automatically

### Create Your First Tweet
1. Click **"Tweet"** in the navbar (or go to home)
2. Type your tweet (max 280 characters)
3. Optionally upload an image
4. Click **"Tweet"**

### Explore the App
- **Home**: View all tweets from all users
- **Profile**: Click your username → "My Profile"
- **Edit Profile**: Add a bio and profile picture
- **Tweet Feed**: Like, retweet, and see all tweets

### Admin Panel
1. Go to: `http://localhost:8000/admin/`
2. Login with your superuser account
3. Manage users, tweets, likes, and retweets

---

## 🔗 Important URLs

| Page | URL |
|------|-----|
| Home Feed | `http://localhost:8000/tweet/feed/` |
| Create Tweet | `http://localhost:8000/tweet/create/` |
| My Profile | `http://localhost:8000/tweet/profile/admin/` |
| Edit Profile | `http://localhost:8000/tweet/profile/edit/` |
| Admin Panel | `http://localhost:8000/admin/` |
| Login | `http://localhost:8000/tweet/login/` |
| Register | `http://localhost:8000/tweet/register/` |

---

## 💾 Default Admin Credentials

```
Username: admin
Email: admin@example.com
Password: admin123
```

**Change the password after first login!**

---

## 🛑 Stop the Server

Press: **CTRL + C** in the terminal

---

## ❌ Troubleshooting

### Error: "Port 8000 already in use"
```bash
python manage.py runserver 8001
```

### Error: "No module named 'django'"
Make sure virtual environment is activated:
```bash
.\.venv\Scripts\activate
```

### Database Issues
Reset the database:
```bash
del db.sqlite3
python manage.py migrate
```

### Static Files Not Loading
```bash
python manage.py collectstatic --noinput
```

---

## 📚 Features Checklist

- ✅ User Registration & Login
- ✅ Create Tweets
- ✅ Edit Tweets
- ✅ Delete Tweets
- ✅ Like Tweets
- ✅ Retweet Tweets
- ✅ View User Profiles
- ✅ Follow/Unfollow Users
- ✅ Upload Profile Pictures
- ✅ Add Bio to Profile
- ✅ Upload Tweet Images
- ✅ Admin Panel
- ✅ Responsive Design

---

## 🎨 Customize

### Change App Title
Edit `templates/base.html`:
- Find: `<title>{% block title %}Tweet App{% endblock %}</title>`
- Replace with your title

### Change Colors
Edit `templates/base.html` in `<style>` section:
```css
body {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}
```

### Add New Models
1. Edit `tweet/models.py`
2. Run: `python manage.py makemigrations`
3. Run: `python manage.py migrate`
4. Register in `tweet/admin.py`

---

## 📱 Test on Mobile

In the same network:
1. Find your computer IP: `ipconfig` (look for IPv4 Address)
2. On mobile, visit: `http://<YOUR_IP>:8000/tweet/feed/`

---

## 🚢 Deploy to Production

See `README.md` for production deployment instructions.

---

## 💡 Tips & Tricks

- **Character Counter**: Real-time counter as you type tweets
- **Profile Pictures**: Supported formats: JPG, PNG, GIF
- **Timestamps**: All tweets show creation time
- **Responsive Design**: Works on desktop, tablet, and mobile

---

## 🆘 Need Help?

1. Check `README.md` for detailed documentation
2. Review Django docs: https://docs.djangoproject.com/
3. Check browser console (F12) for JavaScript errors
4. Run: `python manage.py check` for system issues

---

**You're all set! Start tweeting! 🎉**
