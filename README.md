# Sudiksha Srivastav

I study biotechnology at JIIT Noida, with an AI/ML minor, and I'm doing the IIT Madras data science BS on the side. Most of my free time goes into code though, mainly search, retrieval and the occasional computer vision project.

I like projects where I can open the box and see how the thing works. That's why I wrote a search engine instead of calling someone else's.

## Search

**Netraa** is the project that taught me the most. It's a search engine with an async crawler, my own index, BM25 for relevance and PageRank on top for link structure. Nothing is wrapped around an existing search library. [Repo](https://github.com/SrivastavSudiksha/Netraa_search_engine)

**BioLink** came out of my biotech side. It helps with cancer and diabetes research: you ask a question, it searches the literature with RAG, runs FASTA sequence analysis, and backs its answers with ClinVar and NCBI so you can check where they came from. It can also point out gaps in the existing research. [Repo](https://github.com/SrivastavSudiksha/BioLink_by_CELLOVATE)

## Agents and backend

- [CodeGuardian](https://github.com/SrivastavSudiksha/CodeGuardian) reads pull requests and flags possible bugs and security issues. It uses RAG to look up context while reviewing.
- [JobProcessor](https://github.com/SrivastavSudiksha/JobProcessor) is a background job system. Jobs go into Redis queues, workers pick them up, failures get retried, the ones that keep failing end up in a dead-letter queue, and Prometheus/Grafana show what's going on.
- [PayWorth](https://github.com/SrivastavSudiksha/PayWorth) scores performance and suggests payroll changes from Microsoft 365 data.

## Computer vision

[No_Cheat](https://github.com/SrivastavSudiksha/No_Cheat) is an exam proctor. It checks whether a face is in the frame, where the person is looking, whether anyone else shows up, and whether there are objects that shouldn't be there. The models are custom-trained.

[Sudoku Solver](https://github.com/SrivastavSudiksha/SUDOKU_SOLVER) is a smaller one: photo in, solved puzzle out. OpenCV cleans the image, Tesseract reads the digits, and backtracking solves it.

[smart-icu-surveillance](https://github.com/SrivastavSudiksha/smart-icu-surveillance) uses object detection to monitor an ICU and send automatic alerts.

## Things I built for students

I'm a student, so some projects started from my own problems.

[Placement Engine](https://github.com/SrivastavSudiksha/Placement_Engine) is the biggest one: resume analysis, company matching, skill-gap tracking, a recruiter simulation and a personalised roadmap. [Study_Buddy](https://github.com/SrivastavSudiksha/Study_Buddy) is an Android app for schedules and reminders. [EduPulse](https://github.com/SrivastavSudiksha/EduPulse) looks at study habits and shows trends. [Culture](https://github.com/SrivastavSudiksha/Culture) is a timetable planner for my own department, and [BioForum](https://github.com/SrivastavSudiksha/BioForum) manages lab equipment, with an AI assistant added.

## Recommenders and other ML

- [CineMatch](https://github.com/SrivastavSudiksha/CineMatch): movies and series based on your mood, with separate profiles (FastAPI, MongoDB, Sentence Transformers)
- [MoodMapper](https://github.com/SrivastavSudiksha/MoodMapper): music and study modes from a text description of your mood
- [CogniCast](https://github.com/SrivastavSudiksha/CogniCast): reads emotion from video, audio and text, then recommends content
- [Disease_Predictor](https://github.com/SrivastavSudiksha/Disease_Predictor) and [Fake_News](https://github.com/SrivastavSudiksha/Fake_News): classification projects

## Stack

Python, FastAPI, TypeScript, React, Kotlin, SQL, MongoDB, Redis, Docker, AWS, OpenCV, Sentence Transformers, FAISS

## Contact

[Portfolio](https://sudiksha-portfolio-eight.vercel.app) · [LinkedIn](https://linkedin.com/in/sudiksha-srivastav-5a026938a/)
