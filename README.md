#project.Dev
This is a flask application that will be deployed on kubernets.
##How to run
pip install -r requirements.txt
python app.py
###Docker
docker build -t flask-app .
docker run -p 5000:5000 flask-app
