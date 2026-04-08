### 🤖 AI CHATBOT USING SPRINGAI

A real-time AI chatbot web application built with **Spring Boot**, **Spring AI (OpenAI integration)**, and a sleek **HTML/JS frontend**. Chat with the AI using a modern interface with clean, structured responses.

---

✨ **Features**

- 🗨️ Real-time chat powered by OpenAI.  
- 💻 Clean and responsive UI for desktop and mobile.  
- 📄 Structured AI responses with bullet points and paragraphs.  
- 🔗 Simple REST API backend using Spring Boot.  
- 🌐 Easy integration with any frontend.  

---

🛠 **Tech Stack**

- **Backend:** Java, Spring Boot, Spring AI (OpenAI)  
- **Frontend:** HTML, CSS, JavaScript  
- **Dependencies:**  
  - Spring Boot Web  
  - Spring AI  
  - OpenAI API Key  
- **Optional:** CORS enabled for frontend-backend communication.  

---

📂 **Project Structure**

- `ChatController.java` – 🛠 Handles chat requests from frontend.  
- `ChatRequest.java` – ✉️ Model representing user input.  
- `ChatResponse.java` – 💬 Model representing AI output.  
- `index.html` – 🌟 Frontend chat interface.  

---
🚀 **Setup Instructions**

1️⃣ **Clone the Repository**

Open your terminal and run:

git clone https://github.com/PraneethPW/AI-Chatbot.git

cd AI-Chatbot


2️⃣ Configure Backend

Open application.properties and add your OpenAI API key:

properties
Copy code
spring.ai.openai.api-key=YOUR_OPENAI_API_KEY


3️⃣ Build and Run Spring Boot App

Run the following commands in your terminal:

bash

Copy code

./mvnw clean install

./mvnw spring-boot:run

The backend will run on http://localhost:8080.


4️⃣ Open Frontend

Open frontend/index.html in a browser.
Chat with the AI using the input box 🖊️.

---

💡 Usage

Type a message in the chat input box 📝.

Press Enter or click Send ▶️.

The AI responds with clean, structured replies ✅.

---

📸 Screenshots

Chat Interface Example

<img width="1897" height="922" alt="Screenshot 2025-10-09 200204" src="https://github.com/user-attachments/assets/bed085c2-c4ae-4691-b320-f0d8e5c4b91b" />
<img width="1874" height="904" alt="Screenshot 2025-10-09 200237" src="https://github.com/user-attachments/assets/2d4fe4ee-09cc-4ac6-8665-94da59e76c95" />
<img width="1901" height="906" alt="Screenshot 2025-10-09 200259" src="https://github.com/user-attachments/assets/537df3f2-bfd5-4480-b01f-369e29dc8fdc" />

---

☁️ Deployed to Heroku https://springai-chatbot-88afbabc08da.herokuapp.com/

---

🔮 Future Enhancements

🔐 Add authentication and user sessions.

📊 Enable nested lists and advanced formatting for AI responses.

⚡ Improve frontend with React/Vue for a dynamic chat experience.

---

📝 License

This project is licensed under the MIT License.

---

👨‍💻 Author

Praneeth Reddy

GitHub: https://github.com/PraneethPW

LinkedIn: https://www.linkedin.com/in/praneethreddy0112/


---





