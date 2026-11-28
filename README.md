# Student Exam Performance Predictor

An end-to-end machine learning project that predicts a student's **math score** from demographic and academic inputs. It covers data ingestion, transformation, model training with hyperparameter tuning, a Flask web app, Docker packaging, and an automated **CI/CD pipeline** that deploys to **AWS (ECR + EC2)** using GitHub Actions.

## Features

- Modular ML pipeline: data ingestion, data transformation, model trainer
- Trains and compares 8 regression models with `GridSearchCV` and selects the best by R² score
- Flask web app with a form for live predictions
- Dockerized for consistent deployment
- GitHub Actions pipeline: build image, push to AWS ECR, deploy to EC2 automatically on every push to `main`
- Custom logging and exception handling

## Tech Stack

| Area | Tools |
|---|---|
| Language | Python 3.11 |
| ML | scikit-learn, XGBoost, CatBoost, pandas, NumPy |
| Web | Flask, HTML templates |
| Containers | Docker |
| CI/CD | GitHub Actions (self-hosted runner) |
| Cloud | AWS ECR, AWS EC2 (Ubuntu), IAM |

## Input Features

| Feature | Type |
|---|---|
| `gender` | categorical |
| `race_ethnicity` | categorical |
| `parental_level_of_education` | categorical |
| `lunch` | categorical |
| `test_preparation_course` | categorical |
| `reading_score` | numeric (0-100) |
| `writing_score` | numeric (0-100) |

**Target:** `math_score`

## Project Structure

```
.
├── .github/workflows/main.yml   # CI/CD pipeline
├── artifacts/                   # train/test data, model.pkl, preprocessor.pkl
├── notebook/                    # EDA and model training notebooks
├── src/
│   ├── components/
│   │   ├── data_ingestion.py
│   │   ├── data_transformation.py
│   │   └── model_trainer.py
│   ├── pipeline/
│   │   ├── predict_pipeline.py
│   │   └── train_pipeline.py
│   ├── exception.py
│   ├── logger.py
│   └── utils.py
├── templates/                   # index.html, home.html
├── application.py               # Flask app
├── Dockerfile
├── .dockerignore
├── req.txt
└── setup.py
```

## Run Locally

```bash
# 1. Clone the repo
git clone https://github.com/Z0ROOOO/AWS-CI-CD-Projects.git
cd AWS-CI-CD-Projects

# 2. Create and activate an environment
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # Linux / macOS

# 3. Install dependencies
pip install -r req.txt

# 4. (Optional) Retrain the model and regenerate artifacts
python src/components/data_ingestion.py

# 5. Start the app
python application.py
```

Open `http://127.0.0.1:5000/predictdata` in your browser.

## Run with Docker

```bash
docker build -t student-performance:latest .
docker run -p 5000:5000 student-performance:latest
```

Then open `http://127.0.0.1:5000/predictdata`.

## CI/CD Pipeline

The workflow in `.github/workflows/main.yml` runs on every push to `main` and has three jobs:

1. **Continuous Integration:** checks out the code and runs lint/test steps.
2. **Continuous Delivery:** builds the Docker image and pushes it to AWS ECR.
3. **Continuous Deployment:** runs on a self-hosted runner on EC2, pulls the latest image from ECR, replaces the old container, and cleans up unused images.

```
git push  →  GitHub Actions  →  Build image  →  Push to ECR  →  EC2 pulls image  →  Container serves app on port 5000
```

### GitHub Secrets required

| Secret | Description |
|---|---|
| `AWS_ACCESS_KEY_ID` | Access key of an IAM user with ECR access |
| `AWS_SECRET_ACCESS_KEY` | Secret key of the same IAM user |
| `AWS_REGION` | AWS region of the ECR repo and EC2 instance (e.g. `ap-southeast-2`) |
| `ECR_REPOSITORY_NAME` | Name of the ECR repository (e.g. `student-performance`) |

### AWS setup summary

1. Create a private **ECR** repository.
2. Create an **IAM user** with `AmazonEC2ContainerRegistryFullAccess` and generate an access key.
3. Launch an **EC2** Ubuntu instance, open inbound ports **22** (SSH) and **5000** (app), and install Docker.
4. Register the instance as a **GitHub self-hosted runner** and run it as a service.
5. Push to `main` and watch the **Actions** tab.

The app is then available at `http://<EC2-public-IP>:5000/predictdata`.

## Screenshots

_Add screenshots here: the prediction form, the successful GitHub Actions run, and the ECR repository._

## Future Improvements

- Use a production WSGI server (Gunicorn) instead of the Flask development server
- Add real unit tests to the CI stage
- Attach an Elastic IP and HTTPS (reverse proxy) to the EC2 instance
- Add model monitoring and automated retraining

## Author

**Abhay Singh**
GitHub: [Z0ROOOO](https://github.com/Z0ROOOO)
