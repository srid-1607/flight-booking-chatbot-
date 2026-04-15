🚀FlyAir  – AI Flight Booking Chatbot

📌 Overview

FlyAir is an intelligent flight booking chatbot system that allows users to search flights, select seats, choose payment methods, and generate a boarding pass with a QR code. The system combines NLP-based intent detection, Flask backend, and an interactive frontend UI.


✨ Features

🤖 Chatbot

Natural conversation flow

Intent-based interaction (booking, queries, etc.)

Smart city detection using fuzzy matching


✈️ Flight Booking

Search flights based on source & destination

Displays available flights dynamically

Removes duplicate flight entries


💺 Seat Selection

Interactive seat layout (A1–C5)

Only one seat selectable at a time


💳 Payment System

Multiple payment options:

UPI

Net Banking

Card


Confirmation step before booking


🎟 Ticket Generation

Generates PDF boarding pass

Includes:

Passenger name

Route details

Seat number

Payment method

QR Code

Airline logo (optional)



🔐 Login System

Basic login authentication

Redirects user to chatbot after login


🛠️ Tech Stack

Backend

Python

Flask

Pandas

NumPy

TensorFlow (for intent model)

ReportLab (PDF generation)

qrcode (QR code generation)


Frontend

HTML

CSS

JavaScript (Vanilla JS)

📂 Project Structure

chatbot/
│
├── app.py                # Main backend (Flask)
├── templates/
│   ├── chat.html        # Chat UI
│   ├── login.html       # Login page
│
├── Data_Train.xlsx      # Flight dataset
├── cnn_model.keras      # Trained model
├── tokenizer.pkl
├── label_encoder.pkl
│
├── logo.png             # Airline logo (optional)
├── ticket.pdf           # Generated ticket
├── qr.png               # Generated QR

⚙️ Installation & Setup

1️⃣ Install dependencies

pip install flask pandas numpy joblib tensorflow reportlab qrcode pillow

2️⃣ Run the application

python app.py

3️⃣ Open in browser

http://127.0.0.1:5000

🔄 Workflow

1. User logs in


2. Chatbot asks for name


3. User enters travel route


4. System shows available flights


5. User selects flight & seat


6. User chooses payment method


7. Booking confirmed


8. Ticket generated with QR
🚀 Future Enhancements

Real-time flight API integration

Database (SQLite / MySQL) for user history

Advanced NLP (BERT / LSTM improvements)

Payment gateway integration

Modern UI (React / animations)

👨‍💻 Author

Sivaranjani 
sri dhanniya 
vidhyavarshini
shri sanjanaa

AI / ML Project – Flight Booking Chatbot



📜 License

This project is for academic and educational purposes.
