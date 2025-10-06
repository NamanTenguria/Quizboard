# QuizBoard

A Django-based quiz application that allows users to create, take, and manage quizzes with a leaderboard system.

## Features

- User authentication and registration
- Create and manage quizzes
- Take quizzes with scoring
- Leaderboard functionality
- User profiles and search
- Responsive web interface

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd quizboard
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Run migrations:
```bash
python manage.py migrate
```

5. Create a superuser:
```bash
python manage.py createsuperuser
```

6. Run the development server:
```bash
python manage.py runserver
```

## Usage

1. Navigate to `http://127.0.0.1:8000/` in your browser
2. Register a new account or login
3. Create quizzes or take existing ones
4. View your scores on the leaderboard

## Project Structure

- `account/` - User authentication and profile management
- `base/` - Base functionality and common utilities
- `quiz/` - Quiz creation, taking, and management
- `templates/` - HTML templates
- `static/` - CSS, JavaScript, and image files
- `media/` - User-uploaded files

## Technologies Used

- Django 4.2.1
- Python 3.x
- SQLite (development)
- HTML/CSS/JavaScript

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is open source and available under the [MIT License](LICENSE).
