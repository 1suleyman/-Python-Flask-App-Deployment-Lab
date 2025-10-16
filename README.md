# 🐍 Python Flask App Deployment Lab

In this lab, I learned how to **deploy a Flask web application** on a Linux server — from cloning the source code and installing dependencies, to configuring the app, changing ports, and running it with both the default Flask server and **Gunicorn** (a production-ready WSGI server).

---

## 📋 Lab Overview

**Goal:**

* Deploy a Flask web app using Python
* Install required packages with `pip`
* Change the Flask app port configuration
* Run the app using Flask (development mode) and Gunicorn (production mode)

**Learning Outcomes:**

* Clone a Python project from GitHub
* Install dependencies via `requirements.txt`
* Identify default host and port in a Flask app
* Modify port settings inside Python code
* Deploy Flask apps using both Flask CLI and Gunicorn

---

## 🛠 Step-by-Step Journey

### **Step 1: Identify Common Python Web Frameworks**

**Question:** Which two are the most widely used web frameworks in Python (as per Stack Overflow)?
✅ **Answer:** Django and Flask

---

### **Step 2: Clone Flask App Repository**

**Task:** Clone the Python app from GitHub into `/opt` directory.

```bash
cd /opt
sudo git clone https://github.com/example/simple-web-app-flask.git
```

✅ Repository cloned successfully into `/opt/simple-web-app-flask`.

---

### **Step 3: Install Requirements**

**Task:** Install Python packages from `requirements.txt`.

```bash
cd /opt/simple-web-app-flask
sudo pip install -r requirements.txt
```

✅ All dependencies installed successfully.
💡 Verify installation using:

```bash
sudo pip list
```

---

### **Step 4: Check Python Version Used by pip**

```bash
pip -V
```

**Output Example:**

```
pip 21.3.1 from /usr/local/lib/python3.9/site-packages (python 3.9)
```

✅ Python version used: **3.9**

---

### **Step 5: Identify Default Flask Port**

Inspect the main application file:

```bash
cat app.py
```

**Output Example:**

```python
app.run(host='0.0.0.0', port=8080)
```

✅ Default port: **8080**

---

### **Step 6: Change Flask Port to 5000**

Edit the Flask app file to use a new port:

```bash
sudo vi app.py
```

➡ Change:

```python
port=8080
```

to:

```python
port=5000
```

Save and exit (`ESC → :wq!`).

✅ Port changed successfully.

---

### **Step 7: Run the Flask App**

Start the Flask app using Python 3:

```bash
python3 app.py
```

💡 Access via browser or terminal:

```
http://localhost:5000
```

✅ Flask app running successfully.

---

### **Step 8: Identify Tools Used for Production**

**Question:** Which tool is **not** used to deploy Flask in production?
✅ **Answer:** Spring Boot (used for Java, not Python)

---

### **Step 9: Stop Flask App and Run with Gunicorn**

Stop the current Flask process using **Ctrl + C**, then install and use Gunicorn:

```bash
sudo pip install gunicorn --upgrade
gunicorn app:app
```

✅ Gunicorn launched successfully (production WSGI server).

---

### **Step 10: Run Gunicorn with 3 Workers (Background Mode)**

**Command:**

```bash
gunicorn -w 3 app:app &
```

💡 `-w 3` starts three worker processes to handle concurrent requests.

✅ Application running in background.

---

### **Step 11: Verify Gunicorn Processes**

```bash
ps -ef | grep gunicorn
```

**Output Example:**

```
root      1456  1342  0 09:42 ?  00:00:00 gunicorn: master [app:app]
root      1458  1456  0 09:42 ?  00:00:00 gunicorn: worker [app:app]
root      1459  1456  0 09:42 ?  00:00:00 gunicorn: worker [app:app]
root      1460  1456  0 09:42 ?  00:00:00 gunicorn: worker [app:app]
```

✅ Total of **4 processes** (1 master + 3 workers).
🏁 **End of Lab**

---

## ✅ Key Commands Summary

| Task                      | Command                                |                |
| ------------------------- | -------------------------------------- | -------------- |
| Clone Flask repo          | `sudo git clone <repo-url>`            |                |
| Install dependencies      | `sudo pip install -r requirements.txt` |                |
| Check Python version      | `pip -V`                               |                |
| Run Flask app             | `python3 app.py`                       |                |
| Run Flask with Gunicorn   | `gunicorn app:app`                     |                |
| Run Gunicorn with workers | `gunicorn -w 3 app:app &`              |                |
| Check processes           | `ps -ef                                | grep gunicorn` |

---

## 💡 Notes / Tips

* `requirements.txt` contains all package dependencies for Python apps.
* Use **Flask’s built-in server** only for testing — not production.
* **Gunicorn** is a production-grade WSGI server ideal for scaling Flask apps.
* Use the `-w` flag in Gunicorn to increase worker processes.
* Always stop the Flask development server before launching Gunicorn.

---

## ✅ References

* [Flask Official Documentation](https://flask.palletsprojects.com/)
* [Gunicorn WSGI Server Guide](https://gunicorn.org/)
* [Pip User Guide](https://pip.pypa.io/en/stable/user_guide/)
* [Stack Overflow Developer Survey – Python Frameworks](https://insights.stackoverflow.com/survey)
