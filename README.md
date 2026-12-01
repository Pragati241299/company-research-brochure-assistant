# 🏢 Company Research & Brochure Assistant

An AI-powered application that researches companies, extracts useful information from their websites, and automatically generates professional company brochures.

Simply provide a **company name and website URL**. The application scrapes relevant website pages, analyzes the extracted information, and generates a concise company brochure. You can also ask follow-up questions and have a conversation about the researched company.

## ✨ Features

- **Website Scraping:** Extracts relevant information from company websites.
- **Smart Page Selection:** Identifies useful pages such as About Us, Careers, Products, and Services.
- **AI-Powered Brochure Generation:** Creates structured and professional company brochures.
- **Interactive Q&A:** Ask questions about the researched company.
- **Conversation Memory:** Maintains conversation context for follow-up questions.
- **Multi-LLM Support:** Designed to work with OpenAI, Groq models.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core application |
| OpenAI API | AI-powered content generation |
| Groq API | Alternative LLM provider |
| Web Scraping | Extracting website content |

## ⚙️ How It Works

1. Enter a company name and website URL.
2. The application scrapes the website.
3. Relevant pages and content are identified.
4. Extracted information is processed by an LLM.
5. An AI-generated company brochure is created.
6. Ask follow-up questions and receive context-aware answers.

## 🚀 Getting Started


###  Create a Virtual Environment

```bash
python3 -m venv .venv
```

Activate it:

**macOS / Linux**
```bash
source .venv/bin/activate
```

**Windows**
```bash
.venv\Scripts\activate
```

###  Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key
GROQ_API_KEY=your_groq_api_key
```

Add the API keys for the providers you intend to use.

### 5. Run the Application

```bash
python main.py
```

## 📂 Project Structure

```text
company-research-brochure-assistant/
│
├── main.py
├── scraper.py
├── requirements.txt
├── .env
├── .gitignore
├── README.md
```

⭐ If you find this project interesting, consider giving it a star!