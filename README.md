# RafikiUDSM

**An AI Assistant for Student Academic and Administrative Support at the
University of Dar es Salaam (UDSM).**

RafikiUDSM is a web-based AI assistant designed to help University of
Dar es Salaam students access academic and administrative information
through a conversational interface. Students can ask questions in
natural language and receive relevant responses grounded in collected
official university information.

## Problem Statement

UDSM students frequently need information about admission procedures,
registration, examination regulations, academic requirements,
accommodation, and other student support services. Finding this
information may require searching multiple university documents,
websites, and notice boards or visiting administrative offices.

Students also commonly rely on classmates, continuing students, and
informal social media or WhatsApp groups for quick answers. Although
these channels are convenient, they can result in misinformation,
misunderstandings, and inconsistent interpretations of university
procedures.

RafikiUDSM aims to provide a more accessible and reliable way to obtain
student-support information by using an AI-powered conversational
platform grounded in official UDSM information sources.

## Project Objectives

1.  Identify students' academic and administrative information needs and
    develop a centralized collection of UDSM information sources. This
    will involve student surveys and interviews, identifying frequently
    asked questions, and collecting relevant documents such as the UDSM
    Prospectus, Almanac, policies, regulations, and support information.
2.  Design and develop a web-based AI assistant that uses Natural
    Language Processing (NLP) and Retrieval-Augmented Generation (RAG)
    to respond to students' academic and administrative inquiries. The
    system will also provide relevant official URLs, email addresses,
    contacts, and office-location information.
3.  Test and evaluate the developed system in terms of functionality,
    response accuracy, and effectiveness in addressing students'
    information needs through User Acceptance Testing (UAT).

## Project Scope

The initial implementation focuses on students of the University of Dar
es Salaam and covers information about:

-   Admission procedures
-   Student and course registration
-   Academic regulations
-   Examination regulations and procedures
-   Graduation requirements
-   Accommodation services
-   Other student support services

The chatbot will accept natural-language questions and retrieve relevant
information from the collected university knowledge base before
generating responses. Where available, responses will include supporting
official website links, email contacts, telephone contacts, and office
locations.

### Limitations

RafikiUDSM will provide information and guidance; it will not perform
official university administrative transactions. In particular, it will
not:

-   Process student admissions.
-   Register students or courses.
-   Process fee payments.
-   Modify examination results or student records.
-   Approve applications or make official decisions about admission,
    graduation, or eligibility for university services.
-   Guarantee real-time updates from university information systems. The
    accuracy and currency of information will depend on the availability
    and collection of updated official documents and sources.

The initial implementation will serve UDSM students and will not cover
other universities or higher-learning institutions.

## Proposed Technology Stack

### Frontend

-   Laravel
-   CSS
-   JavaScript
-   Bootstrap

### Backend

-   Python
-   FastAPI

### Database

-   PostgreSQL

### AI and Information Retrieval

-   OpenAI API or DeepSeek API for language-model capabilities
-   Retrieval-Augmented Generation (RAG) for retrieving relevant
    information from the collected university sources and providing
    context for response generation

### API Testing

-   Postman for testing backend endpoints and verifying requests and
    responses

## Project Methodology

The project will adopt the **Agile Software Development Methodology**,
using iterative and incremental development, continuous testing, and
feedback.

### 1. Requirements Gathering and Analysis

Questionnaires, Google Forms, surveys, and interviews will be used to
identify students' frequently asked questions and challenges in
accessing university information. Relevant official university
documents, regulations, policies, notices, and website information will
also be collected and analyzed.

### 2. System Design

This phase will cover the system architecture, database structure, and
user-interface/user-experience design. The design will define how the
frontend, backend, RAG components, and AI API will interact. Entity
Relationship Diagrams (ERDs), database schemas, workflows, and interface
designs will guide implementation.

### 3. System Development and Implementation

The web application will be developed using the proposed technology
stack. An appropriate language-model API will provide AI capabilities,
while the RAG mechanism will retrieve relevant information from
collected university documents before responses are generated.

### 4. System Testing and Evaluation

Functional testing will verify that system features work as expected.
Response accuracy will be evaluated by comparing generated answers with
verified official UDSM information. User Acceptance Testing (UAT) with
students will assess usability, response relevance, and overall
satisfaction. Feedback will be analyzed to identify errors and areas for
improvement.

### 5. System Deployment

Following UAT and the required improvements, the system will be deployed
so that students can access it through a web browser.

## Expected Significance

RafikiUDSM is expected to:

-   Improve students' access to academic and administrative information.
-   Reduce misinformation among students.
-   Minimize repetitive inquiries directed to university staff.
-   Enhance the student-support experience through timely responses
    supported by reliable information sources.
-   Promote the use of AI technologies in university support services.


