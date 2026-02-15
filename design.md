 **CodeSaarthi – AI Career Copilot**

1\. System Overview

CodeSaarthi is a web-based AI-powered application that generates personalized learning roadmaps for Indian students based on their career goals, skill levels, and available time.

The system uses a frontend interface to collect user inputs and an AI language model to generate structured roadmap outputs.

The architecture is designed to be lightweight, scalable, and easily deployable.

2\. High-Level Architecture

User (Browser)  
        |  
        v  
Frontend (HTML, CSS, JavaScript)  
        |  
        v  
AI Processing Layer (LLM API – OpenAI / Amazon Bedrock / OpenRouter)  
        |  
        v  
Formatted Roadmap Output  
        |  
        v  
Display in Web Interface

Future Extension:  
Frontend → Backend (Python FastAPI) → AWS Services (EC2 / DynamoDB / Bedrock)

3\. System Components

3.1 Frontend Layer

Technology:  
\- HTML  
\- CSS  
\- JavaScript

Responsibilities:  
\- Collect user inputs  
\- Send prompt to AI API  
\- Receive AI response  
\- Format and display structured roadmap  
\- Ensure mobile responsiveness

3.2 AI Processing Layer

Technology Options:  
\- OpenAI API  
\- Amazon Bedrock  
\- OpenRouter  
\- HuggingFace Inference API

Responsibilities:  
\- Process structured prompt  
\- Generate personalized roadmap  
\- Ensure consistent output format  
\- Maintain beginner-friendly language

Prompt Structure Example:

"You are an AI career mentor for Indian students.   
Generate a structured 12-week roadmap for a \[Skill Level\] student   
who wants to become a \[Target Role\], studying \[X\] hours per week.

Include:  
\- Weekly breakdown  
\- Required skills  
\- Projects  
\- Interview prep guidance  
\- Certifications."

3.3 Data Storage (Future Scope)

Current MVP:  
\- No persistent storage required

Future:  
\- AWS DynamoDB for user data  
\- AWS S3 for storing PDF roadmaps  
\- User login system

4\. User Flow Design

Step 1: User opens CodeSaarthi website    
Step 2: User fills input form    
Step 3: User clicks "Generate Roadmap"    
Step 4: Frontend sends structured prompt to AI API    
Step 5: AI generates roadmap    
Step 6: Roadmap displayed in formatted layout  

Optional Future:  
\- Download as PDF  
\- Save progress  
\- Share roadmap

5\. Data Flow

Input Data:  
\- Skill Level  
\- Target Role  
\- Hours per Week  
\- Duration

Processing:  
\- JavaScript constructs structured prompt  
\- API call made to LLM service  
\- AI generates text response

Output:  
\- Parsed and formatted roadmap  
\- Displayed in structured HTML sections

6\. Security Considerations

\- API keys stored securely (not exposed in production)  
\- HTTPS usage for deployment  
\- No sensitive personal data collected  
\- Minimal data retention

7\. Scalability Design

The architecture supports scaling through:

\- Backend integration using FastAPI  
\- Hosting on AWS EC2  
\- AI integration via Amazon Bedrock  
\- Load balancing for high user traffic

This ensures enterprise-level scalability in future versions.

8\. Performance Considerations

\- Lightweight frontend for fast loading  
\- Single API call per roadmap generation  
\- Optimized prompt structure  
\- Responsive design for mobile users

9\. UI Design Principles

\- Minimal and clean layout  
\- Beginner-friendly interface  
\- Clear input sections  
\- Structured output formatting  
\- Mobile-first approach

10\. Future Architecture (Advanced Version)

User  
  |  
Frontend (React / Next.js)  
  |  
Backend API (FastAPI)  
  |  
AI Layer (Amazon Bedrock)  
  |  
Database (DynamoDB)  
  |  
Storage (S3)

Additional Features:  
\- Resume analysis  
\- Skill gap detection  
\- AI mock interviews  
\- Local language support  
\- Voice assistant integration  
11\. Deployment Strategy (MVP)

\- GitHub repository  
\- GitHub Pages hosting  
\- API integration for AI responses  
\- Publicly accessible demo link

12\. Design Justification

The design prioritizes:

\- Simplicity  
\- Speed of development  
\- AI integration clarity  
\- Scalability potential  
\- Real-world impact

This ensures the MVP is achievable within hackathon constraints while demonstrating strong technical vision.

