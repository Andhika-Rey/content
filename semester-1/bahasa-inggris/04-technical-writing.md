# Technical Writing for IT
**Persona:** Sarah Mitchell, M.A. in Applied Linguistics
**Course:** Bahasa Inggris (English)
**Code:** 00004
**SKS:** 2
**Semester:** 1
**Date:** 2025-12-18
**Level:** Intermediate
**Keywords:** technical writing, documentation, README, API docs, code comments, email

---

## 1. Introduction

```
TECHNICAL WRITING FOR IT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Technical writing is the art of communicating COMPLEX INFORMATION    │
│  in a CLEAR, CONCISE, and ACCESSIBLE way. For IT professionals,       │
│  this skill is essential for creating documentation, writing emails,  │
│  and collaborating with teams.                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LEARNING OBJECTIVES:                                                  │
│                                                                         │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐  │
│  │  WRITE            │  │  CREATE           │  │  COMMUNICATE      │  │
│  │  DOCUMENTATION    │  │  CLEAR            │  │  PROFESSIONALLY   │  │
│  │                   │  │  COMMENTS         │  │                   │  │
│  │  README files,    │  │  Explain code     │  │  Emails, reports, │  │
│  │  API docs, and    │  │  for other        │  │  and technical    │  │
│  │  user guides      │  │  developers       │  │  proposals        │  │
│  └───────────────────┘  └───────────────────┘  └───────────────────┘  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WHY TECHNICAL WRITING MATTERS:                                        │
│  • Documentation is how your code communicates beyond the editor      │
│  • Good docs reduce support questions and onboarding time             │
│  • Clear communication builds professional reputation                  │
│  • Many companies evaluate writing skills during hiring                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. README Files

### 2.1 Elements of a Good README

```
README FILE STRUCTURE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  A README.md is the FIRST DOCUMENT people see in your repository.     │
│  It should answer: What? Why? How?                                     │
│                                                                         │
│  ESSENTIAL SECTIONS:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. PROJECT TITLE                                               │   │
│  │     → Clear, descriptive name                                   │   │
│  │     → Optional: Logo or badge                                   │   │
│  │                                                                  │   │
│  │  2. DESCRIPTION                                                 │   │
│  │     → What does the project do?                                │   │
│  │     → Why is it useful?                                        │   │
│  │     → Who is it for?                                           │   │
│  │                                                                  │   │
│  │  3. INSTALLATION                                                │   │
│  │     → Prerequisites                                            │   │
│  │     → Step-by-step installation commands                       │   │
│  │                                                                  │   │
│  │  4. USAGE                                                       │   │
│  │     → Basic examples                                           │   │
│  │     → Code snippets                                            │   │
│  │     → Screenshots (if applicable)                              │   │
│  │                                                                  │   │
│  │  5. FEATURES                                                    │   │
│  │     → Key features list                                        │   │
│  │                                                                  │   │
│  │  6. CONTRIBUTING (for open source)                              │   │
│  │     → How to contribute                                        │   │
│  │     → Coding standards                                         │   │
│  │                                                                  │   │
│  │  7. LICENSE                                                     │   │
│  │     → MIT, Apache, GPL, etc.                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 README Example

```markdown
# TaskMaster

A simple command-line task management tool for developers.

## Description

TaskMaster helps developers organize their daily tasks without
leaving the terminal. It supports categories, priorities, and
due dates.

## Installation

```bash
npm install -g taskmaster-cli
```

## Usage

```bash
# Add a task
taskmaster add "Fix login bug" --priority high

# List all tasks
taskmaster list

# Mark task as done
taskmaster done 1
```

## Features

- ✅ Add, edit, delete tasks
- ✅ Priority levels (low, medium, high)
- ✅ Due date reminders
- ✅ Export to JSON

## License

MIT License
```

---

## 3. API Documentation

### 3.1 API Documentation Structure

```
API DOCUMENTATION ESSENTIALS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FOR EACH API ENDPOINT, DOCUMENT:                                      │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. ENDPOINT & METHOD                                           │   │
│  │     GET /api/users                                              │   │
│  │     POST /api/users                                             │   │
│  │                                                                  │   │
│  │  2. DESCRIPTION                                                 │   │
│  │     What does this endpoint do?                                 │   │
│  │                                                                  │   │
│  │  3. PARAMETERS                                                  │   │
│  │     • Path parameters: /users/{id}                             │   │
│  │     • Query parameters: ?page=1&limit=10                       │   │
│  │     • Request body (for POST/PUT)                              │   │
│  │                                                                  │   │
│  │  4. REQUEST EXAMPLE                                             │   │
│  │     Headers, body, authentication                              │   │
│  │                                                                  │   │
│  │  5. RESPONSE                                                    │   │
│  │     • Success response (200, 201)                              │   │
│  │     • Error responses (400, 401, 404, 500)                     │   │
│  │                                                                  │   │
│  │  6. EXAMPLE                                                     │   │
│  │     Complete request and response example                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 API Documentation Example

```
API DOCUMENTATION EXAMPLE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ## Get User by ID                                                     │
│                                                                         │
│  Retrieves information about a specific user.                          │
│                                                                         │
│  **Endpoint:** `GET /api/users/{id}`                                  │
│                                                                         │
│  **Path Parameters:**                                                  │
│  ┌──────────┬──────────┬────────────────────────────────────┐         │
│  │ Name     │ Type     │ Description                        │         │
│  ├──────────┼──────────┼────────────────────────────────────┤         │
│  │ id       │ integer  │ The unique identifier of the user  │         │
│  └──────────┴──────────┴────────────────────────────────────┘         │
│                                                                         │
│  **Headers:**                                                          │
│  ┌──────────────────┬──────────────────────────────────────┐          │
│  │ Authorization    │ Bearer {access_token}                │          │
│  └──────────────────┴──────────────────────────────────────┘          │
│                                                                         │
│  **Success Response (200 OK):**                                        │
│  ```json                                                               │
│  {                                                                     │
│    "id": 1,                                                            │
│    "username": "johndoe",                                              │
│    "email": "john@example.com",                                        │
│    "created_at": "2024-01-15T10:30:00Z"                               │
│  }                                                                     │
│  ```                                                                   │
│                                                                         │
│  **Error Response (404 Not Found):**                                   │
│  ```json                                                               │
│  {                                                                     │
│    "error": "User not found",                                          │
│    "code": 404                                                         │
│  }                                                                     │
│  ```                                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Code Comments

### 4.1 Types of Comments

```
CODE COMMENTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TYPES OF COMMENTS:                                                    │
│                                                                         │
│  1. INLINE COMMENTS (explain specific lines)                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  user_count = len(users)  # Get total number of active users   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. BLOCK COMMENTS (explain sections of code)                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  # This section handles user authentication.                   │   │
│  │  # It validates the token and checks permissions               │   │
│  │  # before allowing access to protected resources.              │   │
│  │  def authenticate(token):                                       │   │
│  │      ...                                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. DOCSTRINGS (document functions/classes)                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  def calculate_total(items, tax_rate=0.1):                     │   │
│  │      """                                                        │   │
│  │      Calculate the total price including tax.                  │   │
│  │                                                                  │   │
│  │      Args:                                                      │   │
│  │          items (list): List of item prices.                    │   │
│  │          tax_rate (float): Tax rate. Default is 0.1 (10%).    │   │
│  │                                                                  │   │
│  │      Returns:                                                   │   │
│  │          float: Total price with tax.                         │   │
│  │                                                                  │   │
│  │      Example:                                                   │   │
│  │          >>> calculate_total([10, 20, 30])                     │   │
│  │          66.0                                                   │   │
│  │      """                                                        │   │
│  │      subtotal = sum(items)                                      │   │
│  │      return subtotal * (1 + tax_rate)                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Comment Best Practices

```
COMMENT BEST PRACTICES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ✓ DO:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Explain WHY, not WHAT (the code shows what)                 │   │
│  │  • Keep comments up-to-date with code changes                  │   │
│  │  • Write complete sentences                                    │   │
│  │  • Document edge cases and assumptions                         │   │
│  │  • Use docstrings for public functions and classes            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ✗ DON'T:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • State the obvious                                           │   │
│  │    BAD:  i = i + 1  # Increment i by 1                        │   │
│  │                                                                  │   │
│  │  • Leave outdated comments                                     │   │
│  │    BAD:  # TODO: Fix this bug (from 3 years ago)              │   │
│  │                                                                  │   │
│  │  • Use comments instead of clear code                          │   │
│  │    BAD:  x = 86400  # Number of seconds in a day              │   │
│  │    GOOD: SECONDS_PER_DAY = 86400                              │   │
│  │                                                                  │   │
│  │  • Write essay-length comments                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GOOD vs BAD EXAMPLES:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  BAD:  # Loop through users                                    │   │
│  │  for user in users:                                             │   │
│  │                                                                  │   │
│  │  GOOD: # Filter out inactive users to reduce API calls        │   │
│  │  for user in users:                                             │   │
│  │      if user.is_active:                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Professional Email Writing

### 5.1 Email Structure

```
PROFESSIONAL EMAIL STRUCTURE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SUBJECT LINE                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Be specific and descriptive                                 │   │
│  │  • Include action if needed: [ACTION REQUIRED]                 │   │
│  │                                                                  │   │
│  │  ✗ "Question"                                                  │   │
│  │  ✓ "Question: API Integration for Project X"                  │   │
│  │                                                                  │   │
│  │  ✗ "Update"                                                    │   │
│  │  ✓ "[Update] Sprint 5 Progress Report - Dec 18"               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. GREETING                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FORMAL    : Dear Mr./Ms. [Last Name],                         │   │
│  │  SEMI-FORMAL: Hello [First Name],                               │   │
│  │  INFORMAL  : Hi [First Name],                                   │   │
│  │  TEAM      : Hi Team, / Hello Everyone,                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. OPENING                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • State the purpose immediately                               │   │
│  │  • "I am writing to..."                                        │   │
│  │  • "I wanted to follow up on..."                               │   │
│  │  • "Thank you for your email regarding..."                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. BODY                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Keep paragraphs short (2-4 sentences)                       │   │
│  │  • Use bullet points for multiple items                        │   │
│  │  • Be direct and concise                                       │   │
│  │  • One email = one topic                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. CLOSING                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Clear call to action if needed                              │   │
│  │  • "Please let me know if you have any questions."            │   │
│  │  • "I look forward to your response."                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  6. SIGN-OFF                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FORMAL: Best regards, / Sincerely,                            │   │
│  │  SEMI  : Best, / Kind regards,                                 │   │
│  │  CASUAL: Thanks, / Cheers,                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Email Examples

```
PROFESSIONAL EMAIL EXAMPLES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  EXAMPLE 1: Requesting Information                                     │
│  ═══════════════════════════════════════════════════════════════════   │
│                                                                         │
│  Subject: Question: API Rate Limits for Integration                    │
│                                                                         │
│  Hi Sarah,                                                              │
│                                                                         │
│  I am working on integrating your API into our application and        │
│  have a question about rate limits.                                     │
│                                                                         │
│  Could you please clarify:                                              │
│  • What is the maximum number of requests per minute?                  │
│  • Are there different limits for different endpoints?                 │
│  • Is there a way to request a higher limit?                           │
│                                                                         │
│  I would appreciate any documentation you could share on this.        │
│                                                                         │
│  Thank you for your help.                                               │
│                                                                         │
│  Best regards,                                                          │
│  John Smith                                                             │
│  Junior Developer, ABC Company                                          │
│                                                                         │
│  ═══════════════════════════════════════════════════════════════════   │
│                                                                         │
│  EXAMPLE 2: Reporting a Bug                                            │
│  ═══════════════════════════════════════════════════════════════════   │
│                                                                         │
│  Subject: [BUG] Login Page - 500 Error on Submit                       │
│                                                                         │
│  Hi Team,                                                               │
│                                                                         │
│  I found a bug on the login page that needs attention.                │
│                                                                         │
│  **Issue:** Users receive a 500 error when clicking the login         │
│  button.                                                                 │
│                                                                         │
│  **Steps to Reproduce:**                                               │
│  1. Go to /login                                                        │
│  2. Enter valid credentials                                             │
│  3. Click "Submit"                                                      │
│                                                                         │
│  **Expected:** User is redirected to dashboard.                        │
│  **Actual:** 500 Internal Server Error                                 │
│                                                                         │
│  I have attached the error log. Please prioritize this as it          │
│  affects all users.                                                      │
│                                                                         │
│  Thanks,                                                                 │
│  Maria                                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Technical Reports

### 6.1 Report Structure

```
TECHNICAL REPORT STRUCTURE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SECTIONS:                                                             │
│                                                                         │
│  1. TITLE PAGE                                                         │
│     → Project name, author, date, version                             │
│                                                                         │
│  2. EXECUTIVE SUMMARY                                                  │
│     → One-page overview for busy readers                              │
│     → Problem, solution, key findings                                  │
│                                                                         │
│  3. INTRODUCTION                                                       │
│     → Background, purpose, scope                                       │
│                                                                         │
│  4. METHODOLOGY                                                        │
│     → How the work was done                                           │
│     → Tools and technologies used                                      │
│                                                                         │
│  5. FINDINGS / RESULTS                                                 │
│     → What was discovered or achieved                                  │
│     → Data, charts, screenshots                                        │
│                                                                         │
│  6. ANALYSIS                                                           │
│     → Interpretation of findings                                       │
│     → What does it mean?                                              │
│                                                                         │
│  7. RECOMMENDATIONS                                                    │
│     → Suggested next steps                                             │
│                                                                         │
│  8. CONCLUSION                                                         │
│     → Summary of key points                                           │
│                                                                         │
│  9. APPENDICES                                                         │
│     → Supporting documents, code samples                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Commit Messages

### 7.1 Writing Good Commit Messages

```
COMMIT MESSAGE BEST PRACTICES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FORMAT:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <type>: <subject>                                              │   │
│  │                                                                  │   │
│  │  <body> (optional)                                              │   │
│  │                                                                  │   │
│  │  <footer> (optional)                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TYPES:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  feat     : A new feature                                       │   │
│  │  fix      : A bug fix                                           │   │
│  │  docs     : Documentation changes                               │   │
│  │  style    : Formatting, missing semicolons (no logic change)   │   │
│  │  refactor : Code change without fixing bug or adding feature   │   │
│  │  test     : Adding or updating tests                            │   │
│  │  chore    : Maintenance tasks                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EXAMPLES:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✗ BAD:                                                        │   │
│  │  "fixed stuff"                                                  │   │
│  │  "wip"                                                          │   │
│  │  "updates"                                                      │   │
│  │                                                                  │   │
│  │  ✓ GOOD:                                                       │   │
│  │  "fix: resolve login timeout error on mobile devices"          │   │
│  │  "feat: add user profile image upload"                         │   │
│  │  "docs: update API documentation for v2 endpoints"             │   │
│  │                                                                  │   │
│  │  WITH BODY:                                                      │   │
│  │  "fix: prevent null pointer exception in user service          │   │
│  │                                                                  │   │
│  │   The getUserById method was not checking for null before      │   │
│  │   accessing user properties. Added null check to prevent       │   │
│  │   crash when user is not found.                                │   │
│  │                                                                  │   │
│  │   Fixes #234"                                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Summary

```
TECHNICAL WRITING SUMMARY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KEY PRINCIPLES:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. CLARITY   - Be clear and unambiguous                       │   │
│  │  2. CONCISION - Use only necessary words                       │   │
│  │  3. ACCURACY  - Be precise and correct                         │   │
│  │  4. AUDIENCE  - Know who you're writing for                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DOCUMENT TYPES:                                                       │
│  • README: Project overview, installation, usage                       │
│  • API Docs: Endpoints, parameters, examples                           │
│  • Code Comments: Why, not what; docstrings for functions             │
│  • Emails: Clear subject, concise body, action items                   │
│  • Commit Messages: Type, subject, optional body                       │
│                                                                         │
│  REMEMBER:                                                             │
│  "Write for your reader, not for yourself."                           │
│  "Good documentation is a gift to future developers."                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Exercises

### Exercise 1: README Writing

```
EXERCISE:

Write a README.md for a fictional project called "WeatherCLI"
that displays weather information in the terminal.

Include:
1. Title and description
2. Installation instructions
3. Usage examples
4. Features list
```

### Exercise 2: Professional Email

```
EXERCISE:

Write a professional email to your team lead requesting
an extension on a project deadline. Include:

1. Clear subject line
2. Reason for the request
3. Proposed new deadline
4. What you will accomplish with extra time
```

---

## 10. References

1. Microsoft. (2018). *Microsoft Writing Style Guide*.
2. Google. (2020). *Technical Writing for Developers*.
3. Strunk, W. & White, E. (2000). *The Elements of Style*.
4. GitHub Docs. (2023). *About READMEs*.

---

## 11. Next Topic

In the next session, we will learn about:

**Listening Skills**
- Active listening strategies
- Understanding spoken English
- Note-taking techniques
- Listening for specific information
