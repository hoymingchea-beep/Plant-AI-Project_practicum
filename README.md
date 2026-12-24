# ស្គាល់រុក្ខជាតិ (Plant Finder)
Upload a photo of a plant -> the app tells you its name (Khmer / English) and can say it out loud.

## How it works
1. The user picks a photo (HTML file input).
2. JavaScript sends the photo to the Pl@ntNet API (an AI that recognises plants).
3. Pl@ntNet returns a list of guesses with scores. If the best score is below 0.2, we say "not a plant".
4. We show the name. A Khmer name is looked up in the KH list by genus; otherwise we show English.
5. The speaker button uses the browser's built-in speech (SpeechSynthesis).

## Run
Open index.html on a website (e.g. Netlify), paste your Pl@ntNet API key in Settings.
Never put API keys in the code or on GitHub.
