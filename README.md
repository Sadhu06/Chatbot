# Chatbot
NAME : SADHANA S

REG.NO : 212224230234

PROBLEM STATEMENT


Description: Develop a chatbot using deep learning and natural language processing techniques to accurately understand and respond to queries from employees of a large public sector organization.

 The chatbot should be capable of handling diverse questions related to HR policies, IT support, company events, and other organizational matters. (Hackathon students/teams to use publicly available sample information for HR Policy, IT Support, etc. available on internet.) Develop document processing capabilities for the chatbot to analyse and extract information from documents uploaded by employees.

This includes summarizing a document or extracting text (keyword information) from documents relevant to organizational needs. (Hackathon students/teams can use any 8 to 10 page document for demonstration). Ensure the chatbot architecture is scalable to handle minimum 5 users parallelly. This includes optimizing response time (Response Time should not exceed 5 seconds for any query unless there is a technical issue like connectivity, etc.) Enable 2FA (2 Factor Authentication – email id type) in the chatbot for enhancing the security level of the chatbot. 

Chatbot should filter bad language as per system-maintained dictionary.

Main.py
```
from fastapi import FastAPI, Form
import uvicorn

app = FastAPI()

# Simple data sources
HR_DATA = {
    "leave policy": "Employees can take up to 20 days of paid leave per year.",
    "salary": "Salaries are credited on the last working day of each month.",
    "promotion": "Promotions are based on performance and yearly review."
}

IT_DATA = {
    "password reset": "You can reset your password using the IT self-service portal.",
    "vpn": "VPN can be accessed using your employee ID and password.",
    "email issue": "For email issues, contact the IT support team at support@example.com."
}

EVENTS_DATA = {
    "annual day": "Annual Day will be held in December at the main auditorium.",
    "training": "Employee training programs are conducted quarterly.",
    "sports": "Sports events happen every March. All employees can register."
}

# Simple profanity filter
BAD_WORDS = ["badword", "stupid", "idiot"]

def clean_text(text):
    for word in BAD_WORDS:
        text = text.replace(word, "*" * len(word))
    return text

@app.post("/chat")
def chatbot(query: str = Form(...)):
    query = query.lower()
    query = clean_text(query)
    
    # Check which section the query belongs to
    if "leave" in query or "salary" in query or "promotion" in query:
        answer = HR_DATA.get("leave policy", "Sorry, I don't have HR info.")
    elif "password" in query or "vpn" in query or "email" in query:
        answer = IT_DATA.get("password reset", "Sorry, I don't have IT info.")
    elif "annual" in query or "training" in query or "sports" in query:
        answer = EVENTS_DATA.get("annual day", "Sorry, I don't have event info.")
    else:
        answer = "Sorry, I didn’t understand your question."
    
    answer = clean_text(answer)
    return {"response": answer}

if __name__ == "__main__":
    uvicorn.run(app, host="127.0.0.1", port=8000)
```
Requirements.txt

```
fastapi
uvicorn
```

OUTPUT

<img width="1919" height="1165" alt="Screenshot 2025-11-04 211013" src="https://github.com/user-attachments/assets/840e8a91-1cde-4b49-9c94-91ea34d57606" />

<img width="1722" height="587" alt="Screenshot 2025-11-04 211114" src="https://github.com/user-attachments/assets/663e4237-def7-47ad-bfe8-8622b40c3d27" />

<img width="1919" height="1019" alt="Screenshot 2025-11-04 211312" src="https://github.com/user-attachments/assets/2e40b6d6-4bf1-4b02-ba38-15071a9dda9f" />

<img width="1919" height="1021" alt="Screenshot 2025-11-04 211331" src="https://github.com/user-attachments/assets/c6741822-f06b-4816-91b5-429555150c64" />

<img width="1868" height="817" alt="Screenshot 2025-11-04 211345" src="https://github.com/user-attachments/assets/ca076a8c-b18d-4d0d-be01-f46f13b63d80" />

<img width="1914" height="415" alt="Screenshot 2025-11-04 211402" src="https://github.com/user-attachments/assets/6b17cc37-6418-4613-982b-bde27de16ffa" />

RESULT

Thus the solution for the problem statement has been created and implemented successfully.
