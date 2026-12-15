# Learning Stars

Two offline games for practising English spelling and multiplication on a tablet or computer. Each game runs from a single HTML file with no installation, account or build step.

| My Spelling Star | My Times Table Star |
|:---:|:---:|
| <img src="docs/spelling.png" width="310" alt="Spelling activity menu"> | <img src="docs/multiplication.png" width="310" alt="Times tables activity menu"> |
| 25 British English spellings, dictation and quizzes | 90 facts across tables 2–10, visual groups and flashcards |
| [Game file](My_Spelling_Star.html) · [Parent guide](docs/spelling.txt) | [Game file](My_Times_Table_Star.html) · [Parent guide](docs/multiplication.txt) |

## Getting started

1. Open a game file above and select **Download raw file**, or download and extract the repository ZIP.
2. Open the saved HTML in a browser. On Android, start from **My Files → Downloads**.
3. Choose a learning activity, then practise and review mistakes. Try a short quiz to check progress.

## Offline use and privacy

Both games use vanilla JavaScript, embedded styles and browser APIs. They contain no analytics, ads or external assets. Progress stays in browser storage when available. Using a different browser or moving a file may make earlier progress unavailable.

Speech uses English voices reported as local by the browser. Test playback in Airplane Mode with Wi-Fi off. Android browsers vary in local file and voice support. The spelling guide includes a numbered dictation list for adults.

## Verification

Both games were tested as local files in desktop Chrome with networking disabled. Checks covered the word list, all multiplication facts, scoring, retries, storage fallback and responsive layouts. Speech failures were simulated. Physical Samsung tablet testing remains open.

See the [multiplication test report](docs/multiplication-tests.txt) and the two parent guides for device checks.
