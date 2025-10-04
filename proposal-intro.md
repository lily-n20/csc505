## Introduction
Readability studies often rely on lab-based eye-tracking equipment to evaluate how font, layout, and formatting impact comprehension and reading speed. While effective, this approach is costly, requires specialized hardware, and is difficult to scale outside controlled environments. Recent browser-based approaches using standard webcams such as **WebGazer.js** , offer a path to run studies at scale without specialized equipment. My research asks two questions: **(1)** Can a browser-based system capture gaze data reliably enough compared to traditional lab trackers? **(2)** can browser-based eye tracking combined with comprehension testing move readability research from controlled labs into remote, real-world environments?

This project builds a **Svelte-based platform** that integrates WebGazer.js to simulate a traditional readability experiment. After a short calibration, participants are presented with passages rendered in different fonts and layouts while WebGazer continuously estimates gaze position. The system will log gaze coordinates, fixation times, regressions, and overall reading speed, then pair these indicators with short comprehension quizzes to measure whether attention and comprehension align.  

I currently have a working **frontend prototype** with a Svelte-based interface that displays passages, runs calibration, and integrates with **WebGazer.js** for gaze estimation. While the system can calibrate participants and present text, it does not yet include a backend for storing and analyzing gaze or comprehension data.  

This semester, I plan to **complete the full workflow** by refining calibration accuracy, building a backend for structured logging, and then conducting both pilot and main studies.  

As a **stretch goal**, I'd like to (a) apply machine learning to publicly available datasets (e.g., *Eye of the Tiger*) to test whether noise in gaze data can be smoothed for more accurate analysis, and (b) recruit **20–30 participants** to use a lab-grade eye tracker alongside my web app to directly compare accuracy. These efforts will help answer a broader question: **can a combined interface of browser-based tracking and comprehension tasks enable readability research to move beyond controlled labs into remote, real-world environments?** 

My tech stack and hardware are intentionally lightweight: **Svelte (frontend), WebGazer.js (tracking), Go + SQLite (planned backend), and standard webcams**.

- **Frontend:** Built with **Svelte**, a modern JavaScript framework, to provide a clean interface for calibration, text presentation, and comprehension quizzes. 
- **Eye Tracking Engine:** Integrated with **WebGazer.js**, an open-source browser-based gaze estimation library that uses standard webcams. WebGazer.js continuously estimates gaze position and confidence, allowing the system to approximate metrics such as fixation times, regressions, and overall reading speed.  
- **Backend (Planned):** A lightweight backend will be implemented using **Go** with **SQLite** for initial data storage. 
- **Hardware:** No specialized equipment is required beyond a **standard webcam**. This makes the system highly accessible for participants and reduces costs compared to traditional lab setups.  
- **Analysis Tools (Stretch Goal):** For extended functionality, I plan to use **machine learning methods** (applied to publicly available datasets such as *Eye of the Tiger*) to smooth noisy gaze data and improve accuracy.  


