# SpeakEasy: Voice Flashcards

#### Video Demo: https://www.youtube.com/watch?v=efwsKxmVxjc

#### Description:

SpeakEasy is a browser-based study tool that turns flashcard review into a spoken quiz. The app reads a question aloud with the browser's speech synthesis, listens to the user's answer through the microphone, and decides on its own whether the spoken answer matches the expected one. The live app is at https://anshikaagarwal2010.github.io/speakeasy/ and the source is in this repository.

The idea came from the way I actually study: reading flashcards silently makes it easy to nod along without really recalling the answer. Answering out loud forces a real retrieval, and having the computer listen and grade me makes the experience feel like a quiz rather than passive review.

The whole project is a single `index.html` file. Inside it are the page markup, the styling, and the JavaScript that runs the quiz. The file is organized into a few clear sections: a deck of eight questions on CS50 topics (for example, "What does `malloc` return when it fails?" and "What is binary search, in Big O notation?"), a state block, speech output, speech recognition, answer matching, and the controls. There is no backend and no build step, which was a deliberate choice: speech synthesis and speech recognition are both built into modern browsers, so a Flask server would have added hosting complexity without adding any real functionality. Keeping it static also means the app works from GitHub Pages and offline from a local file.

For speech output, `speak()` wraps `SpeechSynthesisUtterance` at a slightly slower rate, so each question is read clearly. For input, `listen()` creates a `SpeechRecognition` object (or `webkitSpeechRecognition` in Chrome), requests up to three alternative transcriptions, and shows what the user said on screen. If speech recognition is not available, the app tells the user to use Chrome instead of failing silently.

The most interesting design decision was how to grade a spoken answer. Exact string comparison would reject reasonable answers like "a stack" or "the stack". My `normalize()` function lowercases the text, strips punctuation, and rewrites small number words into digits (for example "eight" becomes "8"). Then `isMatch()` accepts the answer if either string contains the other, or if at least 60 percent of the meaningful words in the expected answer appear in the response. That threshold handled the phrases in my tests while still marking wrong answers as wrong. When an answer is incorrect, the app reads the correct answer aloud before moving to the next card.

The deck is shuffled before each run. The score is stored in `localStorage` under the key `se_score`, so progress survives a page reload, and the Reset button clears it. The four controls are Start/Pause, Repeat question, Show answer, and Reset score. The large microphone button starts listening once the quiz is running and pulses while the microphone is active.

A few things could be better. The deck is hardcoded in the page, so adding new cards means editing the JavaScript array rather than importing a file. Speech accuracy varies by microphone and accent, and the matching heuristic could be replaced by a more careful similarity score. Still, the core loop works: hear the question, answer out loud, get immediate feedback. This was the CS50x final project and was built over several days with the course's blessing to use external tools for research and testing.
