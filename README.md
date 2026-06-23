# RafikiUDSM : AI-Powered Virtual Assistant for University of Dar es Salaam Students

# 1. Project Overview

**RafikiUDSM** is a web-based intelligent virtual assistant designed to provide academic and administrative support to students of the University of Dar es Salaam (UDSM). The system utilizes Artificial Intelligence (AI), Natural Language Processing (NLP), and Retrieval-Augmented Generation (RAG) techniques to enable students to interact with the platform using natural language and receive accurate, timely, and context-aware responses.

The system assists students by answering frequently asked questions related to:

* Admissions and registration procedures
* Course registration and academic records
* Academic regulations
* Examination requirements and procedures
* Graduation requirements
* Accommodation services
* Student support services
* University contacts and office information

In addition to answering questions, RafikiUDSM directs users to official university resources including:

* Official websites
* Email addresses
* Telephone contacts
* Office locations
* Support service centers

Where feasible, location services may be integrated to help students identify the physical locations of university offices and service centers.

Unlike traditional information systems that require users to manually search through websites, documents, and notices, RafikiUDSM provides a conversational interface that enables students to obtain information quickly and conveniently.

---

# 2. Problem Statement

Students at the University of Dar es Salaam frequently require information regarding:

* Admission procedures
* Registration processes
* Examination regulations
* Academic requirements
* Accommodation services
* Student support services

Accessing such information often requires navigating multiple university websites, documents, notice boards, or visiting administrative offices physically. This process can be time-consuming, inconvenient, and inefficient.

Many students rely on fellow students, social media groups, and informal communication channels to obtain information. While these sources may provide quick responses, they may also result in misinformation, misunderstandings, and inconsistent interpretations of university regulations and procedures.

Although the University provides information through official websites and documents, there is currently no intelligent and interactive platform that allows students to obtain personalized answers to their inquiries in a simple conversational manner.

Therefore, there is a need for an AI-powered virtual assistant capable of providing accurate, timely, and reliable responses based on official university information sources while directing users to the appropriate offices, contacts, and resources whenever necessary.

---

# 3. Objectives

## 3.1 General Objective

To design and develop an AI-powered web-based virtual assistant that provides accurate academic and administrative support information to students of the University of Dar es Salaam.

## 3.2 Specific Objectives

1. Identify common academic and administrative inquiries frequently asked by UDSM students.
2. Develop a centralized knowledge base containing official university regulations, procedures, policies, and support information.
3. Design and implement a web-based AI virtual assistant capable of responding to student queries using natural language.
4. Integrate support resources such as official links, email contacts, telephone numbers, and office location information into the system.
5. Evaluate the usability, effectiveness, and accuracy of the developed system in supporting students' information needs.

---

# 4. Scope of the Project

The project focuses on developing a web-based virtual assistant that supports academic and administrative inquiries for students of the University of Dar es Salaam.

The system will provide information related to:

* Admissions and registration procedures
* Course registration and academic records
* Examination regulations and result-related information
* Graduation requirements
* Accommodation and student welfare services
* University offices, contacts, and support services
* Frequently asked questions from students

## Limitations

The system will **not** perform administrative transactions such as:

* Fee payments
* Course registration
* Result modifications

Instead, it will provide guidance and direct users to the appropriate official platforms and university offices.

---

# 5. Significance / Expected Outcomes

The proposed system is expected to:

1. Improve accessibility to academic and administrative information.
2. Reduce misinformation among students.
3. Minimize repetitive inquiries directed to university offices.
4. Enhance the student support experience through instant responses.
5. Provide a centralized and reliable information source available 24/7.
6. Promote the adoption of AI technologies within university support services.

---

# 6. Methodology

The project will follow the **Agile Software Development Methodology**, allowing iterative development, continuous testing, and user feedback incorporation throughout the project lifecycle.

## 6.1 Requirements Gathering

* Conduct surveys using Google Forms.
* Conduct interviews and questionnaires with students.
* Identify frequently asked academic and administrative questions.
* Collect official university documents and information sources.

## 6.2 System Design

* Design system architecture.
* Create database schema.
* Design user interfaces.
* Design conversation flows.

## 6.3 System Development

* Develop frontend interfaces.
* Implement backend APIs.
* Integrate AI and Natural Language Processing capabilities.
* Develop and populate the knowledge base.

## 6.4 Testing and Evaluation

* Perform functional testing.
* Conduct usability testing with students.
* Measure response accuracy.
* Measure user satisfaction.

---

# 7. Proposed System Architecture

```text
+--------------------+
|      Students      |
+---------+----------+
          |
          v
+--------------------+
|    Web Frontend    |
| (HTML/CSS/JS)      |
+---------+----------+
          |
          v
+--------------------+
|   FastAPI Backend  |
+---------+----------+
          |
    +-----+-----+
    |           |
    v           v
+-------+   +-----------+
| RAG   |   |PostgreSQL |
|Engine |   | Database  |
+---+---+   +-----------+
    |
    v
+----------------------+
| LLM (Llama/Mistral)  |
| DeepSeek/OpenAI API  |
+----------------------+
    |
    v
+----------------------+
| UDSM Knowledge Base  |
| PDFs, Regulations,   |
| Notices, Policies    |
+----------------------+
```

---

# 8. Proposed Technology Stack

## Frontend

* HTML5
* CSS3
* JavaScript
* Bootstrap (Optional)

## Backend

* Python
* FastAPI Framework

## Database

* PostgreSQL

## Artificial Intelligence

* Llama 3
* Mistral
* Gemma
* DeepSeek API
* OpenAI API

## Retrieval System

* Retrieval-Augmented Generation (RAG)
* Vector Embeddings
* Document Retrieval Pipeline

---

# 9. Key Features

* Natural language question answering
* Academic information support
* Administrative information support
* Official contact recommendations
* Official resource linking
* University office guidance
* Context-aware responses
* Knowledge base search
* 24/7 availability

---

# 10. Future Enhancements

* Multilingual support (English and Swahili)
* Voice-based interaction
* Mobile application
* Student portal integration
* Interactive campus maps
* Real-time university announcements
* Personalized student recommendations

---

# 11. Conclusion

RafikiUDSM seeks to address the challenge of accessing accurate academic and administrative information at the University of Dar es Salaam by providing an AI-powered virtual assistant.

Through the application of Artificial Intelligence, Natural Language Processing, and Retrieval-Augmented Generation technologies, the system will offer students a reliable, efficient, and user-friendly platform for obtaining institutional information and support services.

The successful implementation of this project will contribute to improved student experiences, reduced misinformation, and modernized digital support services within the university.
