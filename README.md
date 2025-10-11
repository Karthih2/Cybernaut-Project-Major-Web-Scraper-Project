````markdown
# Tech Job Portal

**Tech Job Portal** is a **Python-based web application** that automates tech job searches from **Naukri** and **LinkedIn**, providing a **centralized dashboard** to search, filter, save, and download job listings. Built with **Flask**, this portal simplifies the job hunting process by organizing listings in one place.

---

## Features

- **Automated Job Scraping**: Extract job listings from Naukri & LinkedIn automatically.
- **Centralized Dashboard**: View combined search results in a single interface.
- **Search and Filter**: Keyword, location, and company-based job search.
- **Save Jobs**: Save favorite job listings for later reference.
- **Download Jobs**: Export saved jobs to Excel.
- **User Authentication**: Secure login, registration, and session management using Flask-Login.
- **Analytics Overview**: See total jobs per source.

---

## Technologies Used

- **Programming Language**: Python  
- **Framework**: Flask  
- **Scraping**: BeautifulSoup, requests  
- **Database**: MySQL with SQLAlchemy ORM  
- **Data Handling**: pandas  
- **Excel Export**: XlsxWriter  
- **Multi-threading**: concurrent.futures  
- **Authentication**: Flask-Login, Werkzeug  

---

## Installation

1. **Clone the repository**

```bash
git clone https://github.com/<your-username>/tech-job-portal.git
cd tech-job-portal
````

2. **Create a virtual environment and activate it**

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate
```

3. **Install dependencies**

```bash
pip install -r requirements.txt
```

4. **Configure MySQL**

* Create a MySQL database named `tech_job_portal`.
* Update the database URI in `app.py`:

```python
app.config['SQLALCHEMY_DATABASE_URI'] = 'mysql+pymysql://root:<password>@localhost:3306/tech_job_portal'
```

5. **Run the application**

```bash
python app.py
```

Open your browser at [http://127.0.0.1:5000](http://127.0.0.1:5000)

---

## Project Structure

```
tech-job-portal/
│
├── app.py                # Main Flask application
├── scraper.py            # Job scraping scripts
├── models.py             # Database models
├── templates/            # HTML templates for Flask
├── static/               # CSS, JS, and images
├── requirements.txt      # Python dependencies
└── README.md             # Project documentation
```

---

## Future Enhancements

* AI-based job recommendations.
* Resume upload and NLP-based matching.
* Real-time scraping scheduler.
* Support for additional platforms like Indeed, Glassdoor, and Monster.
* Admin dashboard for analytics and user trends.

---

## References

1. [Naukri India – Job Listings](https://www.naukri.com)
2. [LinkedIn Jobs – Job Listings](https://www.linkedin.com/jobs)
3. [BeautifulSoup Documentation](https://www.crummy.com/software/BeautifulSoup/)
4. [Requests Library Documentation](https://docs.python-requests.org/en/latest/)
5. [Pandas Documentation](https://pandas.pydata.org/docs/)
6. [Flask Documentation](https://flask.palletsprojects.com/)
7. [MySQL Documentation](https://dev.mysql.com/doc)

---
If you want, I can also **create a GitHub-ready version with badges, screenshots, and a live demo section** to make it visually appealing and professional.  

Do you want me to do that?
```
