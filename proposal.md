# Browser-Based Eye Tracking for Readability Studies

## Introduction
Eye tracking has long been an essential method in readability research, providing insights into how font, layout, and formatting influence reading speed, regressions, and comprehension. Traditional eye-tracking setups, however, depend on highly accurate but expensive laboratory hardware, costing over $10,000 and requiring specialized space. These constraints limit participant diversity and make large-scale, real-world studies impractical.  

Recent advances in browser-based eye tracking, especially through libraries such as **WebGazer.js**, present an opportunity to make readability research more accessible and scalable. WebGazer.js leverages standard webcams to estimate gaze, enabling studies to run directly in a participant’s browser without specialized hardware. This makes it possible to recruit larger and more diverse groups, while also studying reading behavior in natural environments.  

My research focuses on two primary questions: **(1) Can a browser-based system reliably capture gaze data compared to traditional lab equipment?** and **(2) How do different font styles and layouts affect reading speed, gaze regressions, and comprehension in online environments?**  

At present, I have developed a working prototype that integrates a **Svelte frontend** for displaying passages and running calibration, **WebGazer.js** for real-time gaze estimation, and a **Go + SQLite backend** for logging gaze coordinates, passage IDs, timestamps, and comprehension quiz results. The prototype successfully runs calibration, presents text, and logs data for analysis.  

This semester, I propose to improve calibration accuracy by adding error metrics, expand backend functionality for more robust data storage, and integrate a complete experimental workflow including randomized passage presentation and comprehension quizzes. I will also run pilot tests to validate the system before scaling up to a larger study.  

As a stretch goal, I plan to extend the system by testing additional experimental conditions such as line spacing, paragraph structures, and color contrast, as well as experimenting with machine learning methods to smooth noisy gaze data. My technical stack consists of **Svelte (frontend), Go + SQLite (backend), WebGazer.js (eye-tracking engine), and standard webcams (hardware)**, which together provide an accessible and lightweight platform for experimentation.  

---

## Aim
**What I want to do:** Build and validate a browser-based readability platform that uses webcam-based eye tracking.  
**Why I want to do it:** To remove barriers to conducting readability studies, making them affordable, scalable, and reflective of real-world reading contexts.  
**How I plan to do it:** Improve calibration, integrate gaze tracking with comprehension quizzes, and store structured results through a backend system for analysis.  
**How I will know if I succeed:** If the system reliably records gaze and comprehension data, and if experimental results reproduce known patterns from lab-based studies.  
**Benefits if successful:** The platform would empower educators, designers, and researchers to study typography and comprehension at scale, without requiring costly lab setups.  

---

## Intellectual Merit & Broader Impacts
The intellectual merit of this project lies in validating whether browser-based systems can meet the reliability standards of traditional lab-based eye tracking. Prior work, such as **WebGazer** (Papoutsaki et al., 2016), has shown that webcams can approximate gaze positions, but few studies have applied this technology in structured readability experiments. Research in eye movements (Rayner, 1998) demonstrates strong links between gaze patterns and comprehension, while more recent work (Biedert et al., 2012) shows gaze-based methods can enhance document retrieval and interaction systems. My system will contribute new knowledge on whether these methods hold up in online readability contexts.  

The broader impact is significant: by reducing reliance on expensive equipment, this project democratizes readability research. Educators could test font and layout choices directly in classrooms, designers could validate accessibility features, and researchers could conduct global studies with minimal resource constraints. If successful, this work could transform readability research from an exclusive, lab-bound practice into an inclusive, scalable, and socially impactful tool for improving digital education and accessibility.  

---

## Solo or Group
This is a **solo project**. To ensure consistent progress, I will work iteratively: first refining calibration accuracy, then expanding backend storage and validation tools, followed by pilot testing, and finally conducting the main study with a larger participant group. Working alone allows me to apply my combined expertise in web development, backend design, and data analysis across the entire system. By organizing my work into milestones, I can track progress efficiently and ensure that each stage of the system builds toward the final research goals.  

---

## References
1. Papoutsaki, A., Laskey, J., & Huang, J. (2016). *WebGazer: Scalable Webcam Eye Tracking Using User Interactions.* Proceedings of the 25th International Joint Conference on Artificial Intelligence (IJCAI).  
2. Biedert, R., Hees, J., Dengel, A., & Buscher, G. (2012). *A Robust Method for Gaze-based Document Retrieval.* Proceedings of the ACM SIGIR Conference on Research and Development in Information Retrieval.  
3. Rayner, K. (1998). *Eye Movements in Reading and Information Processing: 20 Years of Research.* Psychological Bulletin, 124(3), 372–422.  
