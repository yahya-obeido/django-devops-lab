# Django Devops Lab

A clean, production-ready Django project scaffold designed for learning and practicing **DevOps workflows**, **CI/CD**, and **deployment best practices** with Django.

This repository serves as a foundation for experimenting with:
- Docker & containerization
- CI/CD pipelines (GitHub Actions, etc.)
- Environment-based configuration
- Cloud deployment (AWS, GCP, Azure, etc.)
- Infrastructure-as-Code concepts

---

## 📁 Project Structure

django-devops-lab/
├── config/ # Django project configuration
│ ├── settings.py
│ ├── urls.py
│ ├── wsgi.py
│ └── asgi.py
├── manage.py
├── requirements.txt # Python dependencies
├── venv/ # Virtual environment (not committed)
├── .gitignore
└── README.md

This layout keeps the **Git repository as the project root**, which is a common and CI/CD-friendly production pattern.

---

## 🚀 Getting Started
### 1️⃣ Clone the repository
```bash
git clone https://github.com/yahya-obeido/django-devops-lab.git
cd django-devops-lab

2️⃣ Create & activate a virtual environment
python -m venv venv


macOS / Linux
source venv/bin/activate


Windows
venv\Scripts\activate


Upgrade pip:
pip install --upgrade pip

3️⃣ Install dependencies
pip install -r requirements.txt

4️⃣ Run the development server
python manage.py runserver


If you see the Django rocket 🚀, everything is working correctly.

📦 Dependency Management

Dependencies are tracked using requirements.txt, generated via:

pip freeze > requirements.txt


This ensures consistent environments across local development, CI pipelines, and production.

🧪 Future Enhancements (Planned)
Docker & Docker Compose
GitHub Actions CI pipeline
Environment variable management
Production-ready settings split
Deployment to cloud infrastructure
Monitoring & logging

🛠️ Requirements
Python 3.10+ (recommended)
pip
Virtual environment support

📄 License
This project is for educational and experimental purposes.
You are free to fork, modify, and extend it.

👤 Author
Yahya Obeido


---

### Final step
Commit it:
```bash
git add README.md
git commit -m "Add project README"
git push