🧮 Simple Math Game
A fun, browser-based math quiz game where players solve arithmetic problems against a 60-second countdown timer. Test your mental math speed across addition, subtraction, multiplication, and division!

🎮 Demo

Open index.html in any modern browser — no server required.


📸 Features

➕ Random math problems using +, -, *, /
🔢 Multi-operand expressions (e.g. 45 + 32 * 17)
🎯 4 multiple-choice answer options per question
⏱️ 60-second countdown timer
🏆 High score tracking (per session)
✅ Instant correct/incorrect feedback
📱 Responsive design for mobile and desktop


🗂️ Project Structure
simple-math-game/
├── index.html      # Game layout and structure
├── simple.css      # Styling and responsive design
└── simple.js       # Game logic and interactivity

🚀 Getting Started
Prerequisites
No installations needed — just a web browser!
Run Locally

Clone the repository:

bash   git clone https://github.com/your-username/simple-math-game.git

Navigate into the project folder:

bash   cd simple-math-game

Open the game:

bash   open index.html
   # or just double-click index.html in your file explorer

🕹️ How to Play

Click Start Game to begin the countdown.
A math problem appears at the top — solve it mentally.
Click the correct answer from the 4 options shown.
Each correct answer adds +1 to your score.
The game ends when the 60-second timer runs out.
Your High Score is saved for the session.
Click Reset Game to start fresh at any time.


🧠 Game Logic
OperationProblem Format+num1 + num2 * num3-num1 - num2 + num3*num1 * num2 / num3/num1 / num2

Numbers are randomly generated between 10 and 99.
Wrong answer options are randomized offsets from the correct answer.
Division and multiplication answers are displayed to 2 decimal places.


🛠️ Built With
TechnologyPurposeHTML5Structure & layoutCSS3Styling & animationsJavaScriptGame logic

📱 Responsive Design
The game adapts to smaller screens (≤ 600px) with adjusted font sizes and button padding for a smooth mobile experience.

🔧 Possible Improvements

 Add difficulty levels (Easy / Medium / Hard)
 Persistent high score using localStorage
 Sound effects for correct/incorrect answers
 Leaderboard support
 Animated transitions between questions


📄 License
This project is open source and available under the MIT License.

🙌 Contributing
Contributions, issues, and feature requests are welcome!

Fork the repo
Create your feature branch: git checkout -b feature/your-feature
Commit your changes: git commit -m 'Add your feature'
Push to the branch: git push origin feature/your-feature
Open a Pull Request
