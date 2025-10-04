# Browser-Based Eye Tracking for Readability Studies

## Introduction
Readability studies often rely on lab-based eye-tracking equipment to evaluate how font, layout, and formatting impact comprehension and reading speed. While effective, this approach is costly, requires specialized hardware, and is difficult to scale outside controlled environments. Recent work shows that webcam-based systems such as **WebGazer.js** can approximate gaze patterns directly in the browser, lowering barriers to conducting attention and readability studies.  

This project builds a **Svelte-based platform** that integrates WebGazer.js to simulate a traditional readability experiment. After a short calibration, participants are presented with passages rendered in different fonts and layouts while WebGazer continuously estimates gaze position. The system will log gaze coordinates, fixation times, regressions, and overall reading speed, then pair these indicators with short comprehension quizzes to measure whether attention and comprehension align.  

Currently, I have a functioning frontend that supports calibration, passage display, and comprehension quizzes, but I do not yet have a backend to store and analyze gaze data. This semester, I plan to **complete the full workflow** by refining calibration accuracy, building a backend for structured logging, and then conducting both pilot and main studies.  

As a **stretch goal**, I will extend the study in two ways. First, I will apply machine learning to publicly available datasets (e.g., *Eye of the Tiger*) to test whether noise in gaze data can be smoothed for more accurate analysis. Second, I aim to recruit **20–30 participants** to use both a lab-grade eye tracker and my web application simultaneously to evaluate accuracy across methods. Together, these efforts ask a broader question: **can browser-based eye tracking combined with comprehension testing move readability research from controlled labs into remote, real-world environments?** 

My tech stack includes **Svelte (frontend), WebGazer.js (tracking), Go + SQLite (planned backend), and standard webcams** for accessibility and scalability.  

---

## Aim
**What I want to do:**  
I want to develop and validate a browser-based platform for readability studies that uses standard webcams for eye tracking. The system will combine calibration, text presentation, gaze tracking, and comprehension testing into a complete experimental workflow.  

**Why I want to do it:**  
This project builds on my current work at **HAXLab**. Completing this platform is important because it will allow me to take what began as lab-based exploration and finish it as a fully functional, browser-based study system. By moving these studies online, I can also make them more affordable, inclusive, and scalable beyond the lab setting.  

**How I plan to do it:**  
This semester, I will first focus on refining calibration accuracy, building a backend to log gaze and comprehension data, and integrating the full workflow from calibration through comprehension quizzes. Once the system is completed, I will then run a pilot study on a small group of participants to ensure that the system works as expected. And finally, as a stretch goal, I will test ML-based analysis on public datasets and recruit 20–30 participants to compare my system against a lab-grade tracker.  

**How I will know if I succeed:**  
The project is successful if the platform can reliably log gaze and comprehension data, and if pilot and main studies reproduce patterns observed in traditional lab-based eye tracking (such as regressions with complex fonts). A successful stretch goal would also demonstrate close alignment between my browser-based system and lab hardware.  

**What are the benefits if the project is successful:**  
If successful, this work will provide a scalable and cost-effective tool for educators, researchers, and designers to study typography and reading comprehension outside the lab. It would democratize access to readability research, improve accessibility testing, and enable large-scale studies across diverse and global populations. 

---

## Intellectual Merit & Broader Impacts
The intellectual merit of this project lies in validating whether browser-based systems can meet the reliability standards of traditional lab-based eye tracking. Prior work, such as **WebGazer** (Papoutsaki et al., 2016), has shown that webcams can approximate gaze positions, but few studies have applied this technology in structured readability experiments. Research in eye movements (Rayner, 1998) demonstrates strong links between gaze patterns and comprehension, while More recent work in gaze-based document interaction (Biedert et al., 2012) also highlights the potential of applying gaze data beyond lab settings. By combining these insights, my system aims to contribute to the growing field of human-computer interaction by testing whether browser-based methods can capture meaningful reading behaviors at scale.  

The broader impacts of this work extend to education, accessibility, and digital design. If successful, the platform will make readability research scalable and affordable, removing barriers posed by specialized hardware. Educators could evaluate how different fonts or layouts affect student comprehension in classrooms, while designers could test accessibility features for users with diverse needs. Researchers worldwide would gain the ability to run large-scale studies remotely, diversifying participant pools and improving the generalizability of results.

---

## Solo or Group
I am working on this by myself as continuation from my HAXLab work. I'm planning to follow a milestone-based approach: first refining calibration accuracy, then developing the backend for data storage, and finally running pilot and main studies.


---

## References
1. Papoutsaki, A., Laskey, J., & Huang, J. (2016). *WebGazer: Scalable Webcam Eye Tracking Using User Interactions.* Proceedings of the 25th International Joint Conference on Artificial Intelligence (IJCAI).  
2. Rayner, K. (1998). *Eye Movements in Reading and Information Processing: 20 Years of Research.* Psychological Bulletin, 124(3), 372–422.  
3. Biedert, R., Hees, J., Dengel, A., & Buscher, G. (2012). *A Robust Method for Gaze-based Document Retrieval.* Proceedings of the ACM SIGIR Conference on Research and Development in Information Retrieval.  

