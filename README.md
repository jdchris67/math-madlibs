# ✏️ Math & Mad Libs!

A completely free, browser-based educational game that tricks kids into doing math by rewarding them with silly, custom-built word problems. 

Built as a Progressive Web App (PWA), this game runs entirely in the browser with zero backend requirements. It can be installed directly to an iPad, Chromebook, or desktop home screen for offline play.

## ✨ Features
* **4 Math Operations:** Practice addition, subtraction, multiplication, and division.
* **NLP Grammar Engine:** Integrates `Compromise.js` to actively check if the student actually typed a Noun, Adverb, or Adjective, providing gentle, instant corrections if they get it wrong.
* **Classroom Safe:** Built-in blocklist prevents standard elementary school profanity.
* **Local Storage Streaks:** Saves the student's "Perfect Score" win streak directly to their device.
* **No Build Tools Required:** Uses standalone React and Babel to compile entirely in the browser. Just open `index.html` and play.

---

## 🚀 How to Run and Install

**To run locally:**
Simply download the repository and double-click `index.html` to open it in any modern web browser.

**To install as an App (PWA):**
1. Host the files on a secure HTTPS server (like GitHub Pages).
2. Visit the URL on your tablet or computer.
3. Click the "Share" button (iOS) or the browser menu (Chrome/Android) and select **"Add to Home Screen"** or **"Install App"**.

---

## 🛠️ How to Add Custom Stories

The stories are stored as simple JavaScript objects in the `storyDatabase` array inside `index.html`. You do not need to know how to code to add more! 

You can use any AI (like ChatGPT, Claude, or Gemini) to write new stories for you. Just copy and paste the prompt below into the AI, and it will output the exact code you need to paste into the game.

### The AI Prompt Generator
Copy the text below and fill in the brackets to generate new stories:

> I am building a React Math & Mad Libs game. Write 5 new story objects for **[Choose: Addition / Subtraction / Multiplication / Division]** aimed at an elementary school reading level.
> 
> They must follow this EXACT JSON format. The `m.n1` and `m.n2` variables represent the math numbers. Use HTML `<span class="highlight">` around the math numbers. Ensure the `grammarType` is restricted to only "Noun", "Adjective", "Adverb", or "Person". Keep them funny and engaging!
> 
> ```json
> {
>     "operations": ["+"],
>     "title": "🧪 The Magic Potion",
>     "prompts": [
>         { "key": "witch", "label": "Silly Name", "partOfSpeech": "Proper Noun", "grammarType": "Person" },
>         { "key": "bug", "label": "Type of Bug (Plural)", "partOfSpeech": "Noun", "grammarType": "Noun" }
>     ],
>     "setupText": (w, m) => `Witch ${w.witch} threw <span class="highlight">${m.n1}</span> squishy ${w.bug} into the cauldron...`,
>     "questionText": (w) => `How many total ingredients are in Witch ${w.witch}'s cauldron?`
> }
> ```

Once the AI generates the new blocks, simply paste them into the `storyDatabase` array in your `index.html` file.

---

## 📄 License

This project is open-source and available under the **MIT License**. You are free to use, modify, and distribute this software for personal or classroom use.
