# Brainic

**Four puzzles, one daily run.** Brainic is a mobile-friendly daily puzzle game that combines a five-letter word puzzle, a Connections-style word grouping puzzle, a country guessing challenge, and an IQ-style pattern matrix.

## Play locally

This is a static website, your progress is saved on your browser and can not be moved to a different computer or browser.


For a more production-like local preview, serve the folder with any static file server (for example, `python3 -m http.server` from the project directory), then visit `http://localhost:8000`.

## How to play

At the beginning of each daily run, choose Beginner, Intermediate, or Expert. Beginner uses familiar words, obvious odd-one-out categories, and more direct country clues. Intermediate is balanced. Expert uses less common words, subtler categories, and more demanding clues. Your selected level is saved for the day in this browser. The Word stage selects from a 598-word answer bank in a deterministic shuffled order per level, so everyone on the same local date and level receives the same word, without repeats until that level's bank has cycled once (598 days).

### Stage 1 — Word

Guess a five-letter answer in six tries. Green means a letter is in the correct position, yellow means it appears elsewhere in the answer, and gray means it is not in the answer. The prototype currently accepts any five alphabetic letters; it does not check guesses against a dictionary.

Correctly solving the word unlocks the animated **Word Whiz** badge. The collection also awards **Pattern Finder** for finding all four Connections groups and **World Scout** for guessing the country. Open **Badges** in the top bar to view earned badges, dates, and difficulty levels. The collection is saved in this browser across daily puzzles; it does not sync across devices or browsers.

### Stage 2 — Connections

Sort 16 words into four groups of four. Select four related words and submit the group. Correct groups stay on the board with their category revealed. You can make four mistakes; the game calls out a “one away” guess when three of the four selected words belong together. If you run out of mistakes, the remaining groups are revealed. Find all four groups to earn **Pattern Finder**; solve them without a mistake to also earn **Flawless Link**.

### Stage 3 — Country

Read a clue and guess a country. A wrong guess reveals the next clue. Players get up to three clue-and-guess attempts; after the third incorrect guess, the answer is revealed. A correct guess ends the stage early.

An optional hint panel appears beside the clues. Reveal either the country's continent or the colors on its flag, once per daily puzzle. The flag itself is never shown. Using the optional hint does not consume one of the three clue attempts.

### Stage 4 — Pattern matrix

Study a 3×3 pattern grid with the final tile missing. The daily puzzle can use shapes, colors, arrow directions, or number relationships, with a mix of rule types at every difficulty. Beginner includes direct visual patterns and addition; Intermediate adds alternating fills and multiplication; Expert combines overlapping shape rules and more demanding number patterns. There are 16 matrix puzzles per difficulty before the cycle repeats. A short explanation appears after the choice. Correctly solving the matrix earns the **Pattern Seeker** badge. Completing the full daily run also reveals a rotating affirmation. These are brain teasers, not a standardized IQ test or IQ score.


