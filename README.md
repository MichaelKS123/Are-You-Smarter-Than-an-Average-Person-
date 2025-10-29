# Are You Smarter Than an Average Person?

A fully interactive quiz game inspired by "Who Wants to be a Millionaire" UK version. Test your knowledge across multiple categories and climb the prize ladder to win £1,000,000!

## 🎮 Game Overview

This web-based quiz game challenges players with 15 progressively difficult questions. Answer correctly to advance through the prize ladder, or make one mistake and walk away with your current winnings.

## ✨ Features

### Core Gameplay
- **15 Original Questions**: Challenging questions covering geography, science, history, literature, mathematics, and general knowledge
- **Prize Ladder**: Start at £100 and work your way up to £1,000,000
- **Visual Feedback**: Animated correct/incorrect answer indicators
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices

### Lifelines
- **50:50**: Removes two incorrect answers, leaving one correct and one incorrect option
- **Ask the Audience**: Shows percentage distribution of audience votes (weighted toward the correct answer)
- Each lifeline can only be used once per game

### User Interface
- **Dynamic Prize Ladder**: Highlights current question and completed levels
- **Smooth Animations**: Pulse effect for correct answers, shake effect for wrong answers
- **Modern Design**: Gradient backgrounds and professional color scheme
- **Accessibility**: Clear typography and high contrast for readability

## 🚀 Getting Started

### Installation

1. Download the HTML file
2. No additional setup required - it's a standalone file!

### Running the Game

Simply open the HTML file in any modern web browser:
- Google Chrome
- Mozilla Firefox
- Safari
- Microsoft Edge

**No server required** - runs entirely in the browser with no external dependencies.

## 🎯 How to Play

1. **Start the Game**: The game loads automatically with Question 1
2. **Read the Question**: Each question has four possible answers (A, B, C, D)
3. **Use Lifelines** (Optional): Click lifeline buttons before selecting your answer
4. **Select Your Answer**: Click on your chosen answer button
5. **Progress or End**: 
   - Correct answer advances you to the next question
   - Wrong answer ends the game with your current prize
6. **Complete All 15**: Answer all questions correctly to win £1,000,000!

## 🎲 Lifeline Details

### 50:50
- Removes two incorrect answers from the question
- Leaves one correct and one incorrect answer visible
- Use strategically when you've narrowed it down to two options

### Ask the Audience
- Displays percentage results from a simulated audience poll
- The correct answer typically receives 40-80% of votes
- Useful for questions where you're completely unsure

## 📊 Prize Structure

| Question | Prize Amount |
|----------|-------------|
| 1 | £100 |
| 2 | £200 |
| 3 | £300 |
| 4 | £500 |
| 5 | £1,000 |
| 6 | £2,000 |
| 7 | £4,000 |
| 8 | £8,000 |
| 9 | £16,000 |
| 10 | £32,000 |
| 11 | £64,000 |
| 12 | £125,000 |
| 13 | £250,000 |
| 14 | £500,000 |
| 15 | £1,000,000 |

## 🎨 Technical Details

### Technologies Used
- **HTML5**: Structure and content
- **CSS3**: Styling, animations, and responsive design
- **Vanilla JavaScript**: Game logic and interactivity

### Browser Compatibility
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

### Performance
- Lightweight: Single file under 15KB
- No external dependencies
- Instant loading
- Smooth 60fps animations

## 🔧 Customization

### Adding Your Own Questions

Locate the `questions` array in the JavaScript section:

```javascript
const questions = [
    {
        question: "Your question here?",
        answers: ["A: Option 1", "B: Option 2", "C: Option 3", "D: Option 4"],
        correct: 0  // Index of correct answer (0-3)
    },
    // Add more questions...
];
```

### Modifying Prize Values

Edit the `prizeValues` array:

```javascript
const prizeValues = [
    "£100", "£200", "£300", // etc...
];
```

### Changing Colors

Modify the CSS gradient values in the `<style>` section:
- Background: `.body { background: linear-gradient(...) }`
- Buttons: `.answer-btn { background: linear-gradient(...) }`

## 📱 Responsive Design

The game automatically adapts to different screen sizes:
- **Desktop**: Full grid layout with side-by-side answers
- **Tablet**: Optimized spacing and font sizes
- **Mobile**: Single column layout for easy touch interaction

## 🎓 Question Categories

The 15 questions cover diverse topics:
- Geography (capitals, countries)
- Astronomy (planets, celestial bodies)
- History (events, dates)
- Chemistry (elements, symbols)
- Literature (authors, novels)
- Mathematics (theorems, concepts)
- Biology (anatomy, organs)
- Technology (programming, inventions)
- General Knowledge (miscellaneous facts)

## 🏆 Difficulty Progression

Questions are arranged in increasing difficulty:
- **Questions 1-5**: Moderate difficulty (general knowledge)
- **Questions 6-10**: Challenging (specialized knowledge)
- **Questions 11-15**: Very difficult (expert knowledge)

## 💡 Tips for Success

1. **Read Carefully**: Some questions have tricky wording
2. **Use Lifelines Wisely**: Save them for harder questions (11-15)
3. **Take Your Time**: There's no time limit
4. **Trust Your Knowledge**: Your first instinct is often correct
5. **Strategic 50:50**: Best used when you've eliminated one or two options mentally

## 🔄 Replay Value

- Click "Play Again" to restart with the same questions
- Learn from mistakes and improve your score
- Challenge friends to beat your prize amount

## 📄 License

This project is free to use for personal and educational purposes. Feel free to modify and share!

## 🤝 Contributing

Want to improve the game? Consider:
- Adding more questions
- Creating difficulty levels
- Implementing a timer mode
- Adding sound effects
- Creating themed question packs

## 📞 Support

If you encounter any issues:
1. Ensure you're using a modern browser
2. Check JavaScript is enabled
3. Clear browser cache and reload

## 🎉 Enjoy!

Good luck reaching £1,000,000! Remember, you only need to be smarter than the *average* person... but these questions will truly test your knowledge!

---
## 👤 Author

**Michael Semera**
- LinkedIn: [Michael Semera](https://www.linkedin.com/in/michael-semera-586737295/)
- GitHub: [MichaelKS123](https://github.com/MichaelKS123)
- Email: michaelsemera15@gmail.com

## 📞 Contact & Support

For questions, suggestions, or collaboration opportunities:
- Open an issue on GitHub
- Email: michaelsemera15@gmail.com
- LinkedIn: [Michael Semera](https://www.linkedin.com/in/michael-semera-586737295/)

**Version**: 1.0  
**Last Updated**: October 2023  

**Compatible With**: All modern web browsers
