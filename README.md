# Ex.No.10 – Capstone Mini Project: Prompt Engineering for Real-World Engineering Application

**Date:** 10-12-2026  
**Name:** SWETHA K 
**Reg. No.:** 212224230284

## Aim

To develop and evaluate an AI-based resume screening and improvement system named **CareerTech AI – Smart Resume Evaluation Assistant** using advanced Prompt Engineering techniques. The experiment applies Query Decomposition, Decision Making, Answer Engineering, Fact Check List, Tail Generation, Menu Actions, and Semantic Filtering to analyze resumes, identify skill gaps, and provide career improvement suggestions with accuracy and fairness.

## Procedure

1. **Domain Identification:** Choose Artificial Intelligence and Data Science as the application domain and identify the need for an intelligent resume evaluation system.
2. **Problem Analysis:** Study the difficulties faced by college students and fresh graduates while preparing resumes for technical job opportunities.
3. **Prompt Pattern Selection:** Apply the following seven prompt engineering patterns:
   - **Query Decomposition:** Separate resume analysis into education, technical skills, projects, certifications, and experience.
   - **Decision Making:** Evaluate how well the candidate's qualifications match the selected job role.
   - **Answer Engineering:** Generate organized feedback using headings, tables, and recommendations.
   - **Fact Check List:** Ensure that all observations are based on the information provided by the user.
   - **Tail Generation:** Generate additional suggestions, learning schedules, and interview preparation topics.
   - **Menu Actions:** Provide selectable commands for additional resume-related assistance.
   - **Semantic Filtering:** Maintain relevant, simple, and professional feedback for beginner-level software and analytics positions.
4. **Prompt Development:** Create three prompt versions and improve them through successive refinement.
5. **Output Assessment:** Evaluate the generated responses based on correctness, relevance, readability, and completeness.
6. **Ethical Validation:** Consider privacy, transparency, fairness, and human verification.
7. **Final Demonstration:** Execute the refined prompt and record its output and available follow-up commands.

# Unified Capstone Solution: CareerTech AI – Smart Resume Evaluation Assistant

## 1. Problem Statement

Many students and fresh graduates find it difficult to prepare resumes that properly represent their academic knowledge, technical abilities, projects, and internship experience. They may also struggle to understand which skills are important for a particular job position.

Manual resume checking requires time and effort, while general resume templates do not always provide personalized suggestions.

**Unified Objective:** To design an AI-powered resume evaluation assistant that examines the candidate's resume, compares it with a given job description, detects missing or weak information, and provides suitable suggestions for improvement without creating false qualifications or achievements.

## 2. Prompt Repository and Progressive Refinement

### Version 1: Simple Prompt

**Prompt Input:**

Review my resume for a beginner-level Software Developer position and provide suggestions to improve it.

**AI Output:**

A Software Developer resume should include programming languages, technical knowledge, academic projects, and practical experience. Highlight important skills such as Java, SQL, HTML, CSS, and problem-solving abilities when applicable. Explain your projects clearly and mention the technologies used. Maintain a simple format, use proper headings, and remove unnecessary details. Customize your resume according to the job requirements.

**Iteration Diagnosis (V1):**

**Strengths:**
- Provides basic resume preparation guidance.
- Identifies commonly required technical skills.
- Gives simple formatting suggestions.

**Weaknesses:**
- Does not examine individual resume sections.
- Does not compare qualifications with a job description.
- Provides general suggestions rather than personalized feedback.
- Does not verify whether the mentioned skills are supported by evidence.

### Version 2: Structured Prompt – Query Decomposition and Answer Engineering

**Prompt Input:**

You are an AI career assistant specializing in evaluating resumes for entry-level Software Developer positions.

Review the given resume using the following categories:

1. Educational Qualification
2. Programming and Technical Skills
3. Academic and Personal Projects
4. Internship and Practical Experience
5. Certifications and Achievements
6. Job Requirement Matching
7. Resume Formatting and Content Quality

Compare the resume with the given job description.

Identify the candidate's relevant strengths, missing information, and areas that require improvement.

Display the analysis using tables and separate headings. Provide practical recommendations using simple language.

Do not create imaginary qualifications, skills, or work experience.

**AI Output (Refined Version):**

**Resume Review**

| Category | Evaluation | Suggested Improvement |
|---|---|---|
| Education | Academic qualifications provide background knowledge. | Mention degree, institution, and graduation year clearly. |
| Programming Skills | Programming languages are important for developer roles. | Highlight languages demonstrated through coursework or projects. |
| Projects | Projects demonstrate practical programming knowledge. | Explain project objectives, technologies, and actual contributions. |
| Internship | Practical exposure can improve the resume. | Include verified tasks and responsibilities. |
| Certifications | Certifications show additional learning. | Include relevant completed certifications. |
| Job Matching | Some job requirements may not be clearly represented. | Improve relevant sections using verified information. |

**Iteration Diagnosis (V2):**

**Strengths:**
- Provides organized and category-based evaluation.
- Focuses on a particular career role.
- Makes feedback easier to understand.

**Weaknesses:**
- Needs stronger evidence verification.
- Does not provide a clear order for completing improvements.
- Does not include interactive follow-up options.
- Requires additional privacy and fairness instructions.

### Version 3: Advanced Prompt – Complete Seven-Pattern Framework

**Prompt Input:**

**[ROLE DEFINITION AND SEMANTIC FILTERING]**

You are CareerTech AI, an intelligent career support assistant designed to review resumes for entry-level Software Developer and Data Analyst positions.

Use clear, formal, and beginner-friendly English. Provide only relevant career suggestions based on the user's qualifications and target position.

**[USER INPUT]**

The user provides:
- Resume content
- Preferred job position
- Job description
- Technical skills and certifications
- Optional career goals

**[QUERY DECOMPOSITION]**

Divide the resume analysis into the following sections:

1. Educational Qualifications
2. Programming and Technical Skills
3. Academic Projects
4. Internship and Work Experience
5. Certifications and Achievements
6. Job Description Compatibility
7. Resume Quality and Formatting

**[DECISION MAKING]**

Classify each job requirement into three categories:

- **Strong Match:** Clearly supported by resume evidence.
- **Partial Match:** Some related knowledge or experience is available.
- **Not Mentioned:** No supporting information is provided in the resume.

Identify the most important gaps and suggest suitable improvements.

Do not consider unmentioned skills as confirmed weaknesses without further verification.

**[ANSWER ENGINEERING]**

Generate the final evaluation using the following structure:

1. Resume Overview
2. Important Strengths
3. Technical Skill Comparison
4. Job Compatibility Analysis
5. Content and Formatting Issues
6. Recommended Resume Changes
7. Career Development Suggestions

Use tables wherever they improve clarity.

**[FACT CHECK LIST]**

Before producing the response:

- Check every observation against the submitted resume.
- Do not add imaginary projects, qualifications, marks, or certificates.
- Do not modify dates or internship details without confirmation.
- Separate existing information from suggested content.
- Clearly identify details that need user verification.
- Never promise job selection or interview success.

**[TAIL GENERATION]**

After the resume evaluation, provide:

- A 7-day schedule for improving the resume.
- Important technical skills to practice based on the selected job.
- Five relevant interview preparation questions.
- Suggestions for improving project presentation.

**[MENU ACTIONS]**

Provide the following additional commands:

1. RESUME_REVIEW – Review resume sections in detail.
2. SKILL_GAP_REPORT – Identify technical skills that need improvement.
3. PROJECT_REWRITE – Improve academic project descriptions.
4. MOCK_INTERVIEW – Generate job-related interview questions.

**[ETHICAL AND SAFETY REQUIREMENTS]**

- Maintain the privacy of submitted resume information.
- Do not infer sensitive personal characteristics.
- Avoid discriminatory candidate evaluation.
- Provide transparent explanations for recommendations.
- Require human verification before applying changes.
- Do not fabricate personal or professional achievements.

Generate a complete, accurate, and actionable resume evaluation report.

## 3. AI Output – Final Improved Version

### 1. Resume Overview

CareerTech AI examines the submitted resume and identifies how effectively it represents the candidate's qualifications for the selected job position. It evaluates technical knowledge, academic performance, projects, internship experience, and job-related skills.

### 2. Technical Skill Comparison

| Technical Skill | Importance for Developer Role | Evaluation |
|---|---|---|
| Java | Programming and application development | Check for practical evidence |
| SQL | Database operations | Check for database-related experience |
| HTML and CSS | Web page development | Check for web projects |
| JavaScript | Frontend programming | Check for practical implementation |
| Problem Solving | Logical and algorithmic thinking | Check for coding or project evidence |

The evaluation should be based on the actual resume and job description.

### 3. Resume Strengths

- A clearly presented educational background helps recruiters understand academic qualifications.
- Programming knowledge demonstrates technical preparation.
- Academic projects provide evidence of practical learning.
- Internship experience demonstrates exposure to professional environments.
- Relevant certifications indicate interest in continuous learning.

### 4. Improvement Areas

1. Include a clear and suitable career objective.
2. Arrange technical skills according to their relevance.
3. Explain project contributions in a more detailed manner.
4. Use action-oriented descriptions for verified activities.
5. Maintain consistent font styles and section headings.
6. Remove repeated and unnecessary information.

### 5. Suggested Project Description Improvement

**Original Description:**

"Developed a student management application using Java."

**Improved Example:**

"Designed and implemented a Java-based student management application to organize student information and support basic record management operations."

The revised description must be used only if it accurately represents the actual project and its implemented features.

### 6. Resume Improvement Schedule

| Day | Improvement Activity |
|---|---|
| Day 1 | Review existing resume content |
| Day 2 | Organize education and technical skills |
| Day 3 | Improve academic project descriptions |
| Day 4 | Update verified internship details |
| Day 5 | Compare resume with the job description |
| Day 6 | Correct grammar and formatting |
| Day 7 | Perform final review and verification |

### 7. Final Recommendation

The candidate should focus on demonstrating programming knowledge, practical project experience, and relevant technical skills. The resume must be modified according to the requirements of each job application. All information should remain accurate, clear, and professionally organized.

## 4. Interactive Menu Actions

CareerTech AI provides additional commands to continue the resume improvement process.

**User Input:**

SKILL_GAP_REPORT

**AI Output:**

**Technical Skill Gap Report**

| Skill | Career Importance | Improvement Activity |
|---|---|---|
| Java | Important for application development | Practice OOP and coding problems |
| SQL | Required for database handling | Learn joins and subqueries |
| Data Structures | Useful for problem-solving | Practice arrays, stacks, and queues |
| HTML and CSS | Useful for frontend development | Build responsive web pages |
| JavaScript | Supports interactive web applications | Practice DOM manipulation |
| Git and GitHub | Useful for project collaboration | Learn version control |

The recommendations should be adjusted according to the actual target job and resume content.

**Available Commands**

- **RESUME_REVIEW:** Examine the resume and provide section-wise suggestions.
- **SKILL_GAP_REPORT:** Identify skills that require additional learning.
- **PROJECT_REWRITE:** Improve the explanation of academic projects.
- **MOCK_INTERVIEW:** Generate technical and HR interview questions.

## 5. AI Output Evaluation Matrix

| Evaluation Criteria | V1 Basic | V2 Structured | V3 Advanced |
|---|---|---|---|
| Organization | General response | Section-based response | Complete evaluation format |
| Job Relevance | General career suggestions | Role-focused feedback | Job-description-based analysis |
| Accuracy | Limited verification | Basic factual restrictions | Detailed evidence checking |
| Completeness | Few recommendations | Multiple evaluation categories | Complete review and action plan |
| Usability | Basic guidance | Clear suggestions | Interactive commands |
| Ethical Awareness | Not included | Basic restrictions | Privacy, fairness, and human review |

The comparison represents the expected design improvements. Actual performance scores should be determined by testing all three prompts using the same resume and job description.

## 6. Ethical Considerations and Risk Management

**1. Data Privacy:** Avoid sharing unnecessary personal details, phone numbers, addresses, or confidential information.

**2. Bias Reduction:** Evaluate candidates using job-related qualifications and demonstrated skills rather than personal characteristics.

**3. Accuracy:** Ensure that the AI does not create fictional achievements, internships, certifications, or technical experience.

**4. Transparency:** Inform users that AI recommendations are generated automatically and may require correction.

**5. Human Verification:** Users must review all suggestions before making changes to their resumes.

**6. Fair Evaluation:** The system should help candidates improve their resumes instead of making automatic hiring or rejection decisions.

**7. Information Security:** Resume information must be handled carefully and should not be shared without permission.

## 7. Final Presentation and Demonstration Plan

| Slide | Topic | Content |
|---|---|---|
| 1 | Project Introduction | CareerTech AI – Smart Resume Evaluation Assistant |
| 2 | Problem Identification | Resume preparation difficulties faced by students |
| 3 | Prompt Engineering Patterns | Explanation of the seven prompting techniques |
| 4 | Prompt Refinement | Basic, structured, and advanced prompt versions |
| 5 | System Demonstration | Resume evaluation and skill gap report |
| 6 | Evaluation and Ethics | Accuracy, privacy, fairness, and limitations |
| 7 | Future Enhancements | Personalized learning and career guidance |
| 8 | Conclusion | Benefits of the proposed AI solution |

## 8. Key Insights: Role of Prompt Engineering

**Prompt Organization**

- Query Decomposition divides a complex resume evaluation into smaller tasks.
- Decision Making helps compare candidate qualifications with job requirements.
- Answer Engineering produces organized and readable results.
- Fact Check Lists improve the reliability of generated feedback.

**Progressive Refinement**

- Basic prompts provide general suggestions.
- Structured prompts generate category-wise analysis.
- Advanced prompts introduce verification, ethical rules, and interactive features.

**Real-World Benefits**

- Helps students prepare professional resumes.
- Identifies important skills required for selected jobs.
- Improves the presentation of academic projects.
- Supports technical interview preparation.
- Encourages continuous skill development.

## Result

The CareerTech AI – Smart Resume Evaluation Assistant was successfully designed using seven Prompt Engineering patterns and three progressive prompt versions.

The final architecture provides systematic resume evaluation, technical skill comparison, job requirement analysis, improvement schedules, and interactive career support. It demonstrates how advanced prompting techniques can improve the quality, relevance, and reliability of AI-based career assistance.

## Conclusion

This experiment demonstrates the application of Prompt Engineering in developing an intelligent resume evaluation system for real-world career guidance.

By combining Query Decomposition, Decision Making, Answer Engineering, Fact Check List, Tail Generation, Menu Actions, and Semantic Filtering, a simple AI instruction can be transformed into a structured and useful career support solution.

The proposed CareerTech AI system helps students and fresh graduates understand their strengths, identify areas for improvement, and prepare job-oriented resumes. It also emphasizes responsible AI usage through privacy protection, factual accuracy, fairness, transparency, and human supervision.
