# Assignment Buddy: An AI-Powered Academic Assignment Assistant

Assignment Buddy is a domain-specific chatbot developed for the CSC649 group assignment. It uses a custom academic Question-and-Answer (Q&A) dataset and a Large Language Model (LLM) to provide university students with helpful guidance on academic assignments.

## 2. Project Domain

**Domain: Education ( Academic Assignment Assistance )**

Assignment Buddy focuses on supporting university students in understanding and completing academic assignments.

The chatbot covers the following areas:

- Academic writing and assignment structure.
- Introduction and conclusion writing.
- Research skills and information gathering.
- Critical thinking and analysis.
- Academic referencing (APA, Harvard and IEEE).
- Paraphrasing and plagiarism awareness.
- Group assignment management.
- Time management and study strategies.
- Responsible use of Artificial Intelligence in education.

The purpose is to provide students with accessible academic guidance while encouraging independent learning and academic integrity.

## 3. Team Members

This project is developed collaboratively by three CSC649 group members.

| No. | Name | GitHub Username | Role |
|---|---|---|---|
| 1 | MUHAMMAD AMMAR MUKHRIZ BIN BASRUL HISHAM | itsmukh05 | Project Leader |
| 2 | MOHAMAD IMRAN BIN MOHAMAD ASTURA | mohdmran  | Backend Development  |
| 3 | MUHAMMAD FARHAN DANISH BIN MOHD FAIZAL | farhandnish | Frontend Development |

## 4. How to Run the Project

Demonstration Video : https://youtu.be/QsmyVYwZWUQ?si=4jdMs9mLzDVoizcO

Step 1: Download the Project

- Open the Assignment Buddy GitHub Repository.
- Click Code and Download ZIP.
- Extract the downloaded ZIP file.

Step 2: Open the Project

- Open Visual Studio Code.
- Click File → Open Folder.
- Select the extracted project folder.
- Open Terminal → New Terminal.

Step 3: Create a Virtual Environment

Run:
- py -3.11 -m venv .venv

Step 4: Activate the Virtual Environment

Run these commands:
- Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
- .\.venv\Scripts\Activate.ps1

Step 5: Install Required Libraries

Run:
- python -m pip install -r requirements.txt

Step 6: Set Up the API Key

Copy .env.example and rename the copy to .env:
- Copy-Item .env.example .env

Open .env and add your xAI API key:
- XAI_API_KEY=your_actual_api_key_here

Save the file.

Step 7: Run Assignment Buddy

Run:
- python -m streamlit run app/app.py

## 5. System Architecture

<img width="1085" height="731" alt="Assignment_Buddy_Architecture_Finalise" src="https://github.com/user-attachments/assets/bdfed534-5e05-460e-bfbe-259aee9bd634" />

Assignment Buddy uses a dataset-assisted LLM architecture that combines custom dataset retrieval with the xAI Grok API.

- Frontend (app/app.py): Built with Streamlit to provide the chatbot interface, accept student questions and display responses.
- Dataset (data/assignment_buddy_dataset.csv): Contains 47 academic Question-Answer pairs used as the chatbot's knowledge source.
- Retrieval Engine (src/chatbot.py): Searches the custom CSV dataset for relevant questions and answers based on the user's input.
- LLM Generation (src/chatbot.py): Sends the user's question and relevant retrieved context to the xAI Grok API to generate a response.

## 6. Dataset Description

### 6.1 Dataset Overview

- Dataset Size: 47 Question-Answer pairs stored in data/assignment_buddy_dataset.csv.
- Dataset Format: CSV (Comma-Separated Values)

| Column | Description |
|---|---|
| Question | Academic-related question entered by a student |
| Answer | Suggested answer or guidance for the question |

### 6.2 Dataset Categories

The dataset covers several academic topics:

| Category | Example Topic |
|---|---|
| Assignment Writing | How to structure an assignment |
| Academic Writing | Writing introductions and conclusions |
| Research Skills | Finding and evaluating information |
| Critical Thinking | Analysing arguments and evidence |
| Referencing | APA, Harvard and IEEE citation styles |
| Academic Integrity | Plagiarism and paraphrasing |
| Group Work | Managing group assignments |
| Time Management | Planning assignment deadlines |
| AI in Education | Responsible use of AI tools |

### 6.3 Dataset Example

| Question | Answer |
|---|---|
| How do I write an introduction? | Introduce the topic, provide background information and explain the purpose of the assignment. |
| What is plagiarism? | Plagiarism is presenting another person's work or ideas as your own without proper acknowledgement. |
| What is critical thinking? | Critical thinking involves analysing information, evaluating evidence and developing logical conclusions. |

The dataset is stored locally and used as the chatbot's knowledge source during question retrieval.

### Dataset Sources and References
The Q&A content is developed and reviewed by the project team using academic writing and educational guidance resources. The answers are written in the team's own words.

## 7. Model Details

### 7.1 Large Language Model

Model / API: xAI Grok API
- API Integration: OpenAI Python SDK with the xAI-compatible API endpoint.

Why we chose it:
- Provides natural-language response generation.
- Supports integration through the OpenAI Python SDK.
- Allows the chatbot to use retrieved academic information as additional context.
- Does not require the group to run an LLM locally.

## 8. Limitations

Although Assignment Buddy provides academic assistance, it has several limitations:

1. Dataset Dependency: The quality of retrieved information depends on the accuracy and coverage of the custom dataset.
2. Limited Domain Coverage: The chatbot primarily focuses on academic assignment assistance and may not provide reliable answers outside this domain.
3. Retrieval Limitations: The question-matching method may fail to identify relevant dataset entries when students use significantly different wording.
4. AI-generated Errors: Grok may occasionally generate inaccurate or misleading information.
5. API Dependency: The chatbot requires an internet connection and access to the xAI API.
6. API Usage Costs: API availability and usage depend on the account's credits, rate limits and applicable pricing.
7. Referencing Accuracy: Students should independently verify citations and referencing details.

## 9. Generative AI (GenAI) Usage

Tools Used: ChatGPT and xAI Grok API.

Purpose:
- Generative AI tools were used during the development of Assignment Buddy for:
- Brainstorming project ideas and chatbot features.
- Supporting Python programming and debugging.
- Assisting with API integration.
- Developing and refining sample academic Q&A content.
- Improving project documentation.
- Suggesting chatbot testing scenarios and improvements.

FSKM GenAI Declaration : https://drive.google.com/drive/folders/1OSINYi8ldCiB1VMsQ6ngu6qTEnbY-BcJ?usp=sharing
