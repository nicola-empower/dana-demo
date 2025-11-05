#  Project DANA: Evidence Documentation & Security App Demo

This project is a high-fidelity front-end demonstration of a sensitive digital tool designed to help victims of abuse securely document incidents while maintaining plausible deniability.

It showcases complex **JavaScript/Front-End Logic** and a **Layered Security Architecture**.

##  Key Features & Skills Showcased

* **Plausible Deniability (The Decoy Feature):** The application contains a hidden security layer. Hitting the **Quick Exit** button instantly switches the entire interface to a functional-looking **AI Meal Planner**.
* **Decoy Return Logic:** The switch is reversible only through a deliberately inconspicuous link (`Contact Support` in the decoy footer), demonstrating an understanding of secure user workflows.
* **Complex UI/UX Logic:** Functionality built entirely with vanilla JavaScript, HTML, and Tailwind CSS.
    * Dynamic **Page Navigation** (Dashboard, Reports, Safety Plan).
    * Functional **Modal Management** for incident logging and emergency resources.
    * **Filtering Logic** within the Incident Archive, showcasing data manipulation (simulated).
* **Professional Design:** Utilises Tailwind CSS for a modern, clean, and accessible interface.

##  How to View the Demo

Since this is a single HTML file, you can run the entire demo instantly without installing any dependencies.

1.  **Download/Clone:** Clone or download this repository to your local machine.
2.  **Open the File:** Locate the `index.html` file and open it directly in any modern web browser (e.g., Chrome, Firefox).

### Testing the Security Feature

* **To Activate Decoy:** Click the **"Quick Exit"** button in the bottom-right corner.
* **To Return:** On the Meal Planner decoy page, click the **"Contact Support"** link in the footer.

##  Planned Future Backend Integration

This project is currently a front-end demo for showcase on my portfolio. Future development will involve integrating a full backend to provide real utility:

* **API Integration:** Connecting the Meal Planner to an external AI/Recipe API to generate real meal plans. The AI will have its own purpose as a sentiment analyser in the documenation to summarise the users experince in short form for lawyers and police.
* **Database:** Implementing a database (PostgreSQL) to securely store and encrypt incident records and user data.
* **Authentication:** Adding user login and secure session management. Including not timing out and losing data when the decoy his used. Highly secure autentication for authoriteis, including ther access to multiple users with PIN numbers set by the victim/survivor(s). 
