# TweetApp - Django Full Stack Project

A complete Twitter-like social media application built with Django. Features user authentication, tweet creation/editing, likes, retweets, and user profiles.

## Features

### ✅ Core Features Implemented
- **User Authentication**
  - User Registration with email validation
  - Login/Logout functionality
  - User profiles with bio and profile pictures
  - Follow/Unfollow users

- **Tweet Management**
  - Create tweets (max 280 characters)
  - Edit own tweets
  - Delete own tweets
  - Upload photos with tweets
  - View tweet timeline

- **Social Features**
  - Like/Unlike tweets
  - Retweet functionality
  - View user profiles
  - Follow system
  - User profile page with tweets

- **Admin Panel**
  - Manage users
  - Manage tweets, likes, and retweets
  - View user profiles

## Project Structure

```
fullstack_project/
├── fullstack_project/        # Main project configuration
│   ├── settings.py          # Django settings
│   ├── urls.py              # Main URL configuration
│   ├── wsgi.py              # WSGI configuration
│   └── asgi.py              # ASGI configuration
├── tweet/                   # Tweet application
│   ├── models.py           # Database models (Tweet, Like, Retweet, UserProfile)
│   ├── views.py            # Views for all functionality
│   ├── forms.py            # Django forms
│   ├── urls.py             # URL routing
│   ├── admin.py            # Admin interface configuration
│   ├── signals.py          # Django signals for user profile creation
│   └── migrations/         # Database migrations
├── templates/              # HTML templates
│   ├── base.html          # Base template with navbar
│   ├── index.html         # Landing page
│   ├── register.html      # Registration page
│   ├── login.html         # Login page
│   ├── tweet_list.html    # Tweet feed
│   ├── tweet_form.html    # Create/Edit tweet
│   ├── tweet_confirm_delete.html  # Delete confirmation
│   ├── profile.html       # User profile page
│   └── edit_profile.html  # Edit profile page
├── static/                # Static files (CSS, JS, images)
├── media/                 # User uploaded media
├── db.sqlite3            # SQLite database
├── manage.py             # Django management script
└── requirement.txt       # Project dependencies
```

## Installation & Setup

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### Step 1: Clone/Setup Project
```bash
cd Build_a_full_stack_project_in_Django
```

### Step 2: Create Virtual Environment
```bash
python -m venv .venv
```

### Step 3: Activate Virtual Environment
**Windows:**
```bash
.\.venv\Scripts\activate
```

**Mac/Linux:**
```bash
source .venv/bin/activate
```

### Step 4: Install Dependencies
```bash
pip install -r requirement.txt
```

### Step 5: Navigate to Project
```bash
cd fullstack_project
```

### Step 6: Run Migrations
```bash
python manage.py migrate
```

### Step 7: Create Superuser (Admin Account)
```bash
python manage.py createsuperuser
```
Follow the prompts to create an admin account.

### Step 8: Run Development Server
```bash
python manage.py runserver
```

The application will be available at: **http://localhost:8000**

## Usage

### For Users

1. **Register**: Go to the registration page and create an account
2. **Login**: Use your credentials to login
3. **Create Tweet**: Click "Tweet" button to compose a new tweet
4. **Browse Feed**: View all tweets on the home feed
5. **Like/Retweet**: Interact with tweets using action buttons
6. **View Profiles**: Click on any username to view their profile
7. **Follow Users**: Click the follow button on user profiles
8. **Edit Profile**: Customize your bio and profile picture
9. **Manage Tweets**: Edit or delete your own tweets

### For Admin

1. **Access Admin**: Go to **http://localhost:8000/admin**
2. **Login**: Use your superuser credentials
3. **Manage Content**: 
   - View all users
   - View all tweets
   - View likes and retweets
   - Manage user profiles

## Database Models

### Tweet
```python
- id (Primary Key)
- user (Foreign Key to User)
- text (CharField, max 280 chars)
- photo (ImageField, optional)
- created_at (DateTime)
- updated_at (DateTime)
```

### Like
```python
- id (Primary Key)
- user (Foreign Key to User)
- tweet (Foreign Key to Tweet)
- created_at (DateTime)
- Unique constraint: (user, tweet)
```

### Retweet
```python
- id (Primary Key)
- user (Foreign Key to User)
- tweet (Foreign Key to Tweet)
- created_at (DateTime)
- Unique constraint: (user, tweet)
```

### UserProfile
```python
- id (Primary Key)
- user (OneToOneField to User)
- bio (CharField, max 160 chars)
- profile_picture (ImageField, optional)
- followers (ManyToManyField to User)
- created_at (DateTime)
```

## URL Routes

### Authentication
- `/tweet/register/` - User registration
- `/tweet/login/` - User login
- `/tweet/logout/` - User logout

### Tweets
- `/tweet/feed/` - Tweet feed (timeline)
- `/tweet/create/` - Create new tweet
- `/tweet/<id>/edit/` - Edit tweet
- `/tweet/<id>/delete/` - Delete tweet
- `/tweet/<id>/like/` - Like a tweet
- `/tweet/<id>/retweet/` - Retweet a tweet

### Profile
- `/tweet/profile/<username>/` - View user profile
- `/tweet/profile/edit/` - Edit own profile
- `/tweet/follow/<username>/` - Follow/Unfollow user

### Admin
- `/admin/` - Django admin panel

## Technologies Used

- **Backend**: Django 6.0.5
- **Database**: SQLite3
- **Frontend**: Bootstrap 5, HTML5, CSS3, JavaScript
- **Media Handling**: Pillow (PIL)
- **Python Version**: 3.x

## Features in Detail

### User Authentication
- Secure password hashing with Django's built-in authentication
- Email validation during registration
- Session-based authentication
- Profile auto-creation on user registration

### Tweet Management
- Rich text support
- Image upload functionality
- Character counter (280 char limit)
- Edit/Delete only own tweets
- Timestamps for all tweets

### Social Features
- Like/Unlike system with unique constraints
- Retweet functionality
- Follow/Unfollow users
- User profiles with follower counts
- View user's tweet history

### UI/UX
- Responsive Bootstrap 5 design
- Intuitive navigation
- Real-time character counter
- Smooth interactions
- Mobile-friendly layout

## Testing the Application

### Test User Flow:
1. Register new account
2. Update profile with bio and picture
3. Create a tweet
4. Edit the tweet
5. Create another account
6. Like/retweet from first account
7. Follow/unfollow users
8. View user profiles

### Admin Testing:
1. Go to `/admin/`
2. View all tweets, likes, retweets
3. Manage user accounts and profiles

## Common Commands

```bash
# Run migrations
python manage.py migrate

# Create migrations for model changes
python manage.py makemigrations

# Create superuser
python manage.py createsuperuser

# Run development server
python manage.py runserver

# Access Django shell
python manage.py shell

# Collect static files (for production)
python manage.py collectstatic

# Run tests
python manage.py test
```

## Troubleshooting

### Port 8000 already in use
```bash
python manage.py runserver 8001
```

### Database issues
```bash
# Remove database
rm db.sqlite3

# Run migrations again
python manage.py migrate
```

### Import errors
```bash
# Reinstall requirements
pip install -r requirement.txt
```

### Media not loading
- Check `MEDIA_ROOT` and `MEDIA_URL` in settings.py
- Ensure `/media/` directory exists

## Future Enhancements

- [ ] Direct messaging between users
- [ ] Comments/Replies on tweets
- [ ] Hashtag support and trending
- [ ] Search functionality
- [ ] Notifications system
- [ ] Email notifications
- [ ] Two-factor authentication
- [ ] API endpoints (REST API with Django REST Framework)
- [ ] Real-time updates (WebSockets)
- [ ] Tweet analytics
- [ ] User recommendations

## Security Notes

- Keep `SECRET_KEY` secret in production
- Set `DEBUG = False` in production
- Use environment variables for sensitive data
- Use HTTPS in production
- Implement rate limiting
- Add CSRF protection (already included)

## License

This project is open-source and available for educational purposes.

## Support

For issues or questions:
1. Check the Django documentation: https://docs.djangoproject.com/
2. Review the code comments
3. Check browser console for JavaScript errors
4. Run Django system checks: `python manage.py check`

---

**Happy Tweeting! 🐦**
