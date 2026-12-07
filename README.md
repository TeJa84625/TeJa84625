<div align="center">

<img src="https://capsule-render.vercel.app/api?type=blur&amp;height=300&amp;color=timeGradient&amp;section=header&amp;reversal=false&amp;text=TEJA+GAVARA&amp;textBg=false&amp;fontSize=70&amp;fontAlign=50&amp;fontAlignY=50&amp;rotate=0&amp;strokeWidth=0&amp;descSize=20&amp;descAlign=50&amp;descAlignY=60" alt="TEJA GAVARA blur banner" width="100%" />

<a href="https://tejagavara.vercel.app">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=500&amp;size=20&amp;duration=3000&amp;pause=1000&amp;color=00F5D4&amp;center=true&amp;vCenter=true&amp;width=680&amp;lines=Developer+%7C+Offline+Web+Tools+%2C+POS+%2C+Apps+%26+Cloud;Innovator+%7C+FlavorBot+(MSME+IDEA+Hackathon+5.0)+%26+6-DOF+Hand;Game+Designer+%7C+Imposter+%26+Interactive+Play+Systems;Automator+%7C+Smart+Cooking%2C+IoT+Triggers+%26+Browser+Electronics" alt="Typing SVG" />
</a>

> *"Even the most powerful explosion begins with a small ignition."*

<p>
  <a href="https://tejagavara.vercel.app">
    <img src="https://img.shields.io/badge/PORTFOLIO-0F172A?style=for-the-badge&amp;logo=vercel&amp;logoColor=00F5D4" alt="Portfolio" />
  </a>
  <a href="https://tejagavara.vercel.app/projects.html">
    <img src="https://img.shields.io/badge/PROJECT_LAB-0F172A?style=for-the-badge&amp;logo=codesandbox&amp;logoColor=00F5D4" alt="Project Lab" />
  </a>
  <a href="https://github.com/TeJa84625?tab=repositories">
    <img src="https://img.shields.io/badge/REPOSITORIES-0F172A?style=for-the-badge&amp;logo=github&amp;logoColor=00F5D4" alt="Repositories" />
  </a>
  <a href="https://tejagavara.vercel.app/contact.html">
    <img src="https://img.shields.io/badge/PING_ME-00F5D4?style=for-the-badge&amp;logo=gmail&amp;logoColor=0F172A" alt="Contact" />
  </a>
</p>

</div>

---

### `01 // FOUR-CORE BUILDER MODES` *(Tap any mode to inspect)*

<details>
<summary><b>💻 Developer</b> — <i>Full-stack apps, offline editors, POS billing, expense tools &amp; cloud workflows</i></summary>
<br/>

* **Codelab:** Free, open-source offline web editor for HTML, CSS, and JavaScript—test, share, and download code projects.
* **E-Kottu:** Camera barcode-scanning billing and inventory POS system backed by Google Drive.
* **OutGos:** Daily expense tracker and bill splitter featuring interactive charts, maps, and cloud backups.
* **Vortex &amp; CI Icons:** Privacy-first Android browser (zero saved history/data) and zero-layout-shift mask-based SVG icon library.
* **AI-ML &amp; Cloud (AWS):** Practical experience across AI-ML workflows and AWS cloud infrastructure, backed by **AWS, CISCO, NPTEL, and edX** credentials.

</details>

<details>
<summary><b>💡 Innovator</b> — <i>Patent-style prototyping, MSME-backed robotics &amp; zero-install electronics</i></summary>
<br/>

* **FlavorBot:** Dual-mode smart cooking robot approved under **MSME IDEA Hackathon 5.0**, uniting physical automation with software control.
* **6-DOF Robotic Hand:** Multi-axis articulated robotic hand translating control logic into physical movement.
* **Tantra:** Beginner-friendly browser platform for programming electronics with zero software installation or prior coding experience required.

</details>

<details>
<summary><b>🎮 Game Designer</b> — <i>Social deduction, deduction loops, player tension &amp; interactive play</i></summary>
<br/>

* **Imposter:** Single-device party game (*"Who is the Imposter?"*) built around clue discussion, social deduction, and voting.
* **Playable Systems &amp; Mini-Games:** Designing crisp rules, tight feedback loops, and browser-ready interactive challenges.

</details>

<details>
<summary><b>⚙️ Automator</b> — <i>Repeatable pipelines, sensor-driven triggers, POS &amp; smart kitchen routines</i></summary>
<br/>

* **Automated Cooking Sequences:** Turning multi-step culinary preparation into structured, repeatable machine routines with **FlavorBot**.
* **Billing, Inventory &amp; Expense Automation:** Streamlining barcode checkout, Google Drive sync, and expense tracking with **E-Kottu** and **OutGos**.
* **Event-Driven Logic:** Designing condition-based sensor triggers and automated workflows.

</details>

---

### `02 // INTERACTIVE ARCADE &amp; MINI-GAMES`

<details>
<summary><b>🎲 Mini-Game 1: "Who Is The Imposter?" — Clue Deduction Round</b></summary>
<br/>

Inspired by my game **Imposter**—three players give a one-word clue for the secret word **`PROTOTYPE`**:

* **Player A:** *"Breadboard"*
* **Player B:** *"Iteration"*
* **Player C:** *"Croissant"*

<details>
<summary><b>🕵️ Tap to Reveal the Imposter</b></summary>
<br/>

**Player C is the Imposter!** Player A and Player B connected `PROTOTYPE` to hardware testing and version cycles, while Player C pivoted to a bakery item. Try the full single-device game on my <a href="https://tejagavara.vercel.app/projects.html">Projects Page</a>.

</details>
</details>

<details>
<summary><b>⚙️ Mini-Game 2: Automator Pipeline — Spot the Bottleneck</b></summary>
<br/>

An automated deployment &amp; sensor-sync job runs these four steps:

1. `Read Sensor Telemetry` (`12 ms`)
2. `Validate Payload Schema` (`18 ms`)
3. `Sync Cloud Backup` (`4,800 ms` — synchronous blocking call on main thread)
4. `Update Local UI State` (`8 ms`)

Which step is the primary throughput bottleneck?

<details>
<summary><b>⚡ Tap to Check Diagnosis</b></summary>
<br/>

**Step 3 (`Sync Cloud Backup` at `4,800 ms`)** accounts for **99.2%** of total cycle time (`4,838 ms`). Moving it to an async queue or background worker keeps the UI and sensor loop responsive.

</details>
</details>

<details>
<summary><b>🔌 Mini-Game 3: IoT Logic Gate Challenge — Sensor Trigger</b></summary>
<br/>

An IoT safety node triggers `LOCKDOWN = 1` **only when** `SMOKE_ALERT = 1` **OR** (`GAS_LEVEL_HIGH = 1` **AND** `VENT_FAN_OFF = 1`).

Given:
* `SMOKE_ALERT = 0`
* `GAS_LEVEL_HIGH = 1`
* `VENT_FAN_OFF = 1`

<details>
<summary><b>🔋 Tap to Check Output</b></summary>
<br/>

**Output: `LOCKDOWN = 1` (Triggered!)**  
Because `GAS_LEVEL_HIGH AND VENT_FAN_OFF` is `1 AND 1 = 1`, and `0 OR 1 = 1`. Want to try electronics concepts straight in your browser? Check out **Tantra** on my <a href="https://tejagavara.vercel.app/projects.html">Projects Page</a>.

</details>
</details>

<details>
<summary><b>🕹️ Mini-Game 4: Game Mechanic Tuner — Risk vs. Reward</b></summary>
<br/>

In a fast arcade loop, a **Safe Shot** has `100%` hit chance and awards `+10 pts`, while a **Risky Trick Shot** has `50%` hit chance and awards `+30 pts`.

What is the **expected value (EV)** of the Risky Trick Shot per attempt?

<details>
<summary><b>🎯 Tap to Check Math</b></summary>
<br/>

**Expected Value = `15 pts` (`0.5 × 30 + 0.5 × 0`)**—higher than the `10 pts` Safe Shot if your streak survives variance!

</details>
</details>

---

### `03 // FEATURED WORKSPACE INDEX`

| Project | What It Does | Core Stack &amp; Tags | Explore |
| :--- | :--- | :--- | :--- |
| **FlavorBot** | Dual-mode smart cooking robot (MSME IDEA Hackathon 5.0 approved) | Robotics, IoT, Automation, Hardware-Software | <a href="https://tejagavara.vercel.app/projects.html">Details</a> |
| **6-DOF Robotic Hand** | Multi-axis articulated robotic hand prototype | Robotics, Mechatronics, Control | <a href="https://tejagavara.vercel.app/projects.html">Details</a> |
| **Tantra** | Program electronics in your browser with zero install or prior code | Web App, IoT, Electronics, Education | <a href="https://tejagavara.vercel.app/projects.html">Details</a> |
| **Imposter** | Single-device social deduction party game (*"Who is the Imposter?"*) | Game Design, Multiplayer, Web App | <a href="https://tejagavara.vercel.app/projects.html">Details</a> |
| **Codelab** | Offline HTML/CSS/JS web editor to test, share &amp; download projects | Web App, Code Editor, Open Source | <a href="https://tejagavara.vercel.app/projects.html">Details</a> |
| **E-Kottu** | Camera barcode billing &amp; inventory POS backed by Google Drive | Billing, Inventory, POS, Automation | <a href="https://tejagavara.vercel.app/projects.html">Details</a> |
| **OutGos** | Expense tracker &amp; bill splitter with charts, maps &amp; cloud backup | Finance, Expense Tracker, Maps | <a href="https://tejagavara.vercel.app/projects.html">Details</a> |
| **Vortex &amp; CI Icons** | Zero-history Android browser &amp; fast SVG icon library | Privacy Browser, SVG, CSS | <a href="https://tejagavara.vercel.app/projects.html">Details</a> |

---

### `04 // TECH &amp; TOOLBOX`

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&amp;logo=html5&amp;logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&amp;logo=css3&amp;logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&amp;logo=javascript&amp;logoColor=000000)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&amp;logo=firebase&amp;logoColor=000000)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&amp;logo=amazon-aws&amp;logoColor=white)
![AI-ML](https://img.shields.io/badge/AI--ML-FF6F00?style=flat-square&amp;logo=tensorflow&amp;logoColor=white)
![IoT &amp; Robotics](https://img.shields.io/badge/IoT_%26_Robotics-00979D?style=flat-square&amp;logo=arduino&amp;logoColor=white)
![Game Design](https://img.shields.io/badge/Game_Design-6D28D9?style=flat-square&amp;logo=unity&amp;logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&amp;logo=git&amp;logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&amp;logo=visual-studio-code&amp;logoColor=white)

<div align="center">

**Star ⭐ a repo if something sparks an idea, or reach out at <a href="https://tejagavara.vercel.app/contact.html">tejagavara.vercel.app/contact.html</a>.**

</div>
