# FoodVision

FoodVision is a Flutter mobile app that analyzes pictures of food and provides estimated nutritional information such as calories, protein, carbs, and fats. It connects to an external Python backend powered by Google Gemini AI for image analysis.

We can either take a picture from our phone, or find a picture from our collection.

<img width="400" height="800" alt="initial" src="https://github.com/user-attachments/assets/881b9673-5240-4f6d-8637-71efdab5728c" />

Clicking analyze the app interacts with the backend and with GEMINI. 

<img width="400" height="800" alt="initial" src="https://github.com/user-attachments/assets/d6ff546f-d89a-47c3-803e-750528281bb9" />

After that, we get our results, that include a review of our food, calories, and nutrition breakdown of our food.

<img width="400" height="800" alt="initial" src="https://github.com/user-attachments/assets/d10a0073-a9be-47b6-a41c-51b2d7f70da0" />
<img width="400" height="800" alt="initial" src="https://github.com/user-attachments/assets/1d9afde7-9f0a-4ee3-8883-03f136f6e339" />
<img width="400" height="800" alt="initial" src="https://github.com/user-attachments/assets/41c4b611-fd69-4927-a8d4-66eed8792103" />

## Features

- Capture or upload photos of meals  
- AI-based food recognition and nutrition estimation  
- Clean and responsive Flutter interface  
- Connects to a remote Python backend for processing  

## How It Works

1. The user uploads or takes a photo of their food.  
2. The image is sent to a Python backend (not included in this repository).  
3. The backend uses Google Gemini to analyze the food and estimate nutrition facts.  
4. The results are displayed in the app in a simple, easy-to-read format.

## Tech Stack

- **Flutter** – Frontend mobile application  
- **Python (external backend)** – Handles AI image analysis via Gemini  
- **Gemini API** – Provides food recognition and nutrition estimation

## License

This project is licensed under the MIT License.

## Setup

```bash
git clone https://github.com/yourusername/foodvision.git
cd foodvision
flutter pub get
flutter run 

