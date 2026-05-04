# Dev Process

> **Information Systems Architecture:** The formal configuration of different components of an IT system and their interrelationships.
> **Information Systems Infrastructure:** The composite hardware, software, network resources, and services required for the existence, operation, and management of an enterprise IT environment.

### **Infrastructure (Tech Stack)**
* **Languages:** HTML5 (Semantic landmarks), CSS3 (Custom variables & Creepster font), and JavaScript (ES Modules).
* **Frameworks:** [Bootstrap 5](https://getbootstrap.com/) for the navbar, progress bars, and responsive grid.
* **Deployment:** [GitHub Pages](https://pages.github.com/) for the live frontend and Google Cloud Platform (VM) for external IP access.
* **Testing & QA:** [Nu HTML Validator](https://validator.w3.org/nu/), [WAVE Accessibility tool](https://wave.webaim.org/), and Chrome DevTools for console debugging.
* **Assets:** [Flaticon](https://www.flaticon.com/) for the Grim Reaper icon and [Google Fonts](https://fonts.google.com/) for typography.
* **AI Collaboration:** [Gemini](https://gemini.google.com/) for structural organization and code troubleshooting.

### **Architecture**
The development of **Final Girl: Horror Trivia** followed an organized pipeline to ensure the "Slasher Distance" mechanic functioned correctly:
1.  **Requirement Gathering:** Defined a User Story centered on a high-stakes trivia environment.
2.  **Prototyping:** Created a low-fidelity wireframe (stored in `images/wireframe.png`) to map UI elements.
3.  **Task Management:** Used [GitHub Issues](https://github.com/isabellaorear31-design/horror-trivia/issues) and the **Sprint 99 Milestone** to track progress from local development to repository hosting.
4.  **Modularization:** Separated data handling (`questions.json`) from logic (`game.js`) and storage functions (`storage.js`) to satisfy the requirement for external data retrieval.

### **Takeaway**
If I could give my past self advice at the start of this project, I would say: **"Trust the modular approach from day one."** Initially, I kept logic in one large file, but breaking it into ES Modules made debugging the "Survivor List" JSON packaging much easier. I also would have set up my GitHub Milestone earlier to visualize my development sprints better.
