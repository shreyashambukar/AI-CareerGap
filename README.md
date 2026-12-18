# AI CareerGap

An AI-powered career guidance application that helps students identify skill gaps between their current abilities and their desired technology roles.

AI CareerGap analyses existing skills, identifies missing competencies, and generates personalised learning roadmaps to help students prepare for their target careers.

Supporting **UN Sustainable Development Goal 8: Decent Work and Economic Growth.**

---

## Key Features

- **Skill Gap Analysis:** Compare existing skills against Data Analyst, Data Scientist, AI Engineer, ML Engineer, and Web Developer roles. Users can also provide a custom job description.
- **Personalised Learning Roadmap:** Generate learning plans based on missing skills and weekly availability.
- **Practice Challenges:** Get hands-on exercises for identified skill gaps.
- **Portfolio Project Suggestions:** Receive project ideas to demonstrate newly acquired skills.
- **Interactive Roadmap Tracker:** Track learning progress, check completed tasks, and add notes using browser localStorage.
- **AI Career Mentor:** Ask career-related questions using Google Gemini API, with a fallback response when the AI service is unavailable.
- **PDF Export:** Print or save career assessment results as PDF.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| Google Gemini API | AI-powered career guidance |
| HTML5 | Web page structure |
| CSS3 | Styling and responsive design |
| JavaScript | Interactive roadmap tracker |
| JSON | Career and skill data storage |
| Browser localStorage | Roadmap progress persistence |

---

## Application Workflow

1. Select a target technology role.
2. Enter your existing skills.
3. Provide weekly learning availability.
4. Analyse your skills.
5. Review matched and missing skills.
6. Explore your personalised learning roadmap.
7. Complete practice challenges.
8. Interact with the AI Career Mentor.
9. Track your learning progress.

---

## Installation and Setup

### Prerequisites

- Python 3.10 or later
- pip
- Google Gemini API key (optional, for AI Mentor functionality)

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd AI-CareerGap
```

Replace `YOUR_GITHUB_REPOSITORY_URL` with your actual repository URL.

### 2. Create a Virtual Environment

```powershell
python -m venv .venv
```

### 3. Activate the Virtual Environment

```powershell
.venv\Scripts\Activate.ps1
```

### 4. Install Dependencies

```powershell
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create your `.env` file:

```powershell
Copy-Item .env.example .env
```

Open `.env` and add your Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

Get your API key from [Google AI Studio](https://aistudio.google.com/app/apikey).

**Important:** Never upload your `.env` file or share your API key publicly.

### 6. Run the Application

```powershell
python -m flask --app app run
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

---

## Project Structure

```text
AI-CareerGap/
│
├── app.py
├── career_data.json
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── assess.html
│   └── results.html
│
└── static/
    ├── style.css
    └── roadmap.js
```

---

## Screenshots

Screenshots demonstrating the application's interface and functionality will be added here.

- Home Page
- Career Assessment Form
- Skill Gap Analysis Results
- Personalised Learning Roadmap
- Practice Challenges
- AI Career Mentor Chat

---

## Testing

The following features should be verified before deployment:

- [ ] Home page loads successfully.
- [ ] Career assessment form accepts user inputs.
- [ ] Skill analysis identifies matched and missing skills.
- [ ] Learning roadmap reflects missing skills and weekly availability.
- [ ] Practice challenges are generated.
- [ ] Portfolio project suggestions are displayed.
- [ ] Roadmap tracker saves progress after refreshing.
- [ ] AI Mentor responds to career-related questions.
- [ ] Application handles Gemini API unavailability gracefully.
- [ ] PDF print functionality works correctly.

---

## UN Sustainable Development Goal 8

**Decent Work and Economic Growth**

AI CareerGap supports [UN SDG 8](https://sdgs.un.org/goals/goal8) by helping students understand the skills required for their desired careers.

It aims to reduce the gap between academic learning and industry expectations by providing accessible career guidance, skill assessments, and structured learning recommendations.

---

## License

This project is licensed under the MIT License.
