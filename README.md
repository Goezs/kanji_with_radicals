# Kanji with Radicals

A Python-based, Anki-style flashcard study tool for learning Japanese **kanji, radicals, and vocabulary** in Google Colab. It renders question and answer cards using `matplotlib` with a dark theme and the **Noto Sans JP** font, letting you drill symbols step by step.

## Preview

### Question Card
![Question Card](/assets/showed_question.png)

### Answer Card
![Answer Card](/assets/showed_answer.png)

---

## How It Works

When you start a session with `kanji_anki.initiate_game()`, you can customize your study round:

- **Radical / Complexity Filter (`0`–`5`):**
  - `0`: Basic sounds that make kanjies (`basic_symbols.csv`)
  - `1`: Radicals (some are also kanjies)
  - `2`: Kanjies made with radicals
  - `3`: Kanjies made with kanjies of filter 2
  - `4`: Kanjies made with kanjies of filter 3
  - `5` *(default)*: Vocabulary made based on all kanjies
- **Study Modalities (for Filter `5`):**
  - `0`: **Learning mode** — shows the kanji
  - `1`: **Sound mode** — shows only the sound
  - `2`: **Meaning mode** — shows only the meaning
- **Random State & Skipping:** Set a specific `random_state` to reproduce a study sequence, and optionally skip a number of symbols you have already learned.

During a round:
- `make_round()` displays the next question card. Optional parameters:
  - `left_symbols=True` — prints how many symbols remain in the round.
  - `loading_square=True` — draws a progress square in the bottom-right corner on each run.
- `solution` displays the answer card (kanji, radicals, meaning, and sound).

---

## Guide: Replicating in Google Colab

You can also use the ready-to-run notebook [colab_example.ipynb](/colab_example.ipynb) in this repository, or set it up manually in Google Colab with the steps below:

1. **Open Google Colab** and create a **New Notebook**.
2. **Connect to a runtime** (click **Connect** in the top-right corner).
3. *(Optional)* Add a **Text cell** to track your progress manually:
   ```markdown
   # Your number of kanjies you have learned: 0
   ```
   *(Update this number as you learn more symbols.)*

4. Add a **Text cell** for the setup section:
   ```markdown
   ## Launch effects
   ```

5. Add a **Code cell** to clone the repository, install the Japanese font, and import `kanji_anki`:
   ```python
   !git clone https://github.com/Goezs/kanji_with_radicals
   !cp "/content/kanji_with_radicals/JP_FONTS_test/static/NotoSansJP-Regular.ttf" "/usr/share/fonts/truetype/humor-sans"
   from kanji_with_radicals import kanji_anki
   ```

6. Add a **Code cell** to initialize the game and follow the interactive prompts:
   ```python
   particles_box = kanji_anki.initiate_game()
   ```

7. Add a **Text cell** for the study loop:
   ```markdown
   ## The matter
   ```

8. Add a **Code cell** to show the next question card:
   ```python
   particles_box.make_round(left_symbols=True, loading_square=True)
   ```

9. Add a **Code cell** to reveal the answer card:
   ```python
   particles_box.solution
   ```

10. **Run the cells in order:** run the setup cells once, then alternate running `make_round(...)` and `solution` for each flashcard.
