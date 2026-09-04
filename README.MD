# AgriFish

AgriFish is an AI-powered crop care platform built to help farmers identify crop diseases and get the right guidance quickly.

Farmers can upload crop or leaf images, detect possible diseases, and receive treatment recommendations. If a crop condition is critical, the farmer can book a nearby spray worker for on-field assistance.

The platform also includes multilingual support, voice features, and flexible payment options.

## Features

* AI-based crop disease detection using uploaded images
* Treatment and disease recommendations
* Critical condition detection
* Nearby spray worker booking
* Cash and Razorpay payment options
* Multi-language support
* Voice-based features for better accessibility
* Responsive user interface built with Bootstrap
* Farmer and service-related workflows

## How It Works

1. The farmer uploads an image of a crop or leaf.
2. The AI system analyzes the image and identifies the possible disease.
3. The platform provides information and recommended solutions.
4. If the condition is critical, the farmer can book a nearby spray worker.
5. The farmer can pay using Cash or Razorpay.

## Technology Stack

**Backend**

* Python
* Django

**Frontend**

* HTML
* CSS
* JavaScript
* Bootstrap
* Django Templates

**AI & Services**

* AI/ML for crop disease detection
* OpenAI API for AI-powered features
* Voice features
* Multi-language support

**Payment**

* Razorpay Payment Gateway

**Mobile**

* Flutter (Currently in development)

## Installation

Clone the repository:

```bash
git clone https://github.com/Prabhatmaurya3239/AgriFish.git
cd AgriFish
```

Create and activate a virtual environment:

```bash
python -m venv venv
```

**Windows:**

```bash
venv\Scripts\activate
```

**Linux/macOS:**

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Environment Variables

Create a `.env` file in the project directory and add your configuration:

```env
SECRET_KEY=your_django_secret_key
DEBUG=True

OPENAI_API_KEY=your_openai_api_key

RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```

Do not upload your `.env` file or API keys to GitHub.

## Run the Project

Apply migrations:

```bash
python manage.py makemigrations
python manage.py migrate
```

Start the development server:

```bash
python manage.py runserver
```

Open the application in your browser:

```text
http://127.0.0.1:8000/
```

## Project Architecture

```text
Farmer
   |
   v
Django Web Application
   |
   +---- Crop Image Upload
   |
   v
AI Disease Detection
   |
   +---- Disease Information & Solution
   |
   +---- Critical Condition
             |
             v
      Nearby Spray Worker
             |
             v
    Cash / Razorpay Payment
```

## Flutter Application

A Flutter version of AgriFish is currently under development to provide a more convenient mobile experience for farmers.

## Future Improvements

* Flutter mobile application
* Improved AI disease detection
* Real-time worker tracking
* Weather-based disease alerts
* More regional language support
* Advanced voice assistance
* Crop health history and reports

## Skills Demonstrated

This project demonstrates practical experience with:

* Python and Django
* Full-stack web development
* Bootstrap and responsive UI development
* AI/ML integration
* OpenAI API integration
* Razorpay payment integration
* Multi-language and voice features
* Service booking workflows

## Developer

**Prabhat Maurya**

Full-Stack Developer | AI/ML Enthusiast

**Email:** [prabhatmaurya3239@gmail.com](mailto:prabhatmaurya3239@gmail.com)

**GitHub:** https://github.com/Prabhatmaurya3239

---

AgriFish aims to make crop disease detection and agricultural assistance more accessible by combining AI technology with practical on-field services.
