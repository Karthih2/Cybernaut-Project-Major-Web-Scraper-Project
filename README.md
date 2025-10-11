```markdown
# Tech Job Portal

**Tech Job Portal** is a Python-based web application that automates tech job searches from **Naukri** and **LinkedIn**, providing a **centralized dashboard** to search, filter, save, and download job listings. Built with **Flask**, it simplifies the job hunting process by organizing listings in one place.

---

## Features

- Automated job scraping from Naukri & LinkedIn  
- Centralized dashboard for search and filtering  
- Save and manage favorite jobs  
- Export saved jobs to Excel  
- Secure user authentication  
- Analytics overview: total jobs per platform  

---

## Technologies

- Python, Flask  
- BeautifulSoup, requests  
- MySQL with SQLAlchemy  
- pandas, XlsxWriter  
- Flask-Login, Werkzeug  
- concurrent.futures for multi-threading  

---

## Project Structure

```

tech-job-portal/
├── app.py            # Main Flask app
├── scraper.py        # Scraping scripts
├── models.py         # Database models
├── templates/        # HTML templates
├── static/           # CSS, JS, images
├── requirements.txt  # Python dependencies
└── README.md         # Project documentation

````

---

## Installation

1. Clone the repository:
```bash
git clone https://github.com/<your-username>/tech-job-portal.git
cd tech-job-portal
````

2. Create and activate a virtual environment:

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Configure MySQL:

* Create a database `tech_job_portal`
* Update `app.py` with your credentials:

```python
app.config['SQLALCHEMY_DATABASE_URI'] = 'mysql+pymysql://root:<password>@localhost:3306/tech_job_portal'
```

5. Run the app:

```bash
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser.

---

## Future Enhancements

* AI-based job recommendations
* Resume matching using NLP
* Real-time scraping scheduler
* Support for more platforms (Indeed, Glassdoor, Monster)
* Admin dashboard for analytics

---

If you want, I can also make a **slightly enhanced version with a screenshot section and badges** without losing its clean look. Do you want me to do that?
```
