Password Security Analyzer

A small web app that tells you how hard a password is to guess and generates new ones. It's a single index.html file with no build step, no backend and no API keys, and everything runs in your browser. The interface is in Romanian.

To use it, open index.html in any modern browser. Tailwind and the fonts load from jsDelivr, so the first load needs an internet connection (offline it still works, just without styling). The password field starts with Parola123! as an example, so you can see the analysis straight away.

What it does

As you type, the analyzer works out the size of the character set (R), the entropy in bits (E) and how long a brute-force attack would take on average. It also looks for the things attackers try first: common passwords (leetspeak like P@ssw0rd included), dictionary words, sequences like 123 or abcd, keyboard rows like qwerty, repeated characters or chunks, and years. Whatever it finds gets marked right under the password.

Each pattern is then replaced by what it really costs to guess, which gives an "effective" entropy. The five-step rating, from Foarte slabă (very weak) to Impenetrabilă (impenetrable), is based on that number rather than on the raw formula.

That's why Parola123! comes out as very weak even though the formula gives it 65.5 bits. "Parola" is one of the most common passwords there is and "123" is a sequence, so the effective entropy drops to about 21.5 bits. Pure brute force would take around 85 years, but a dictionary attack with the usual rules finds it instantly.

Below the rating there's a checklist (12+ characters, upper and lowercase, digits, symbols, no obvious patterns), times for three attack scenarios (a rate-limited online login, one GPU, a GPU farm) and a few suggestions for making the password better.

The generator has two modes. Random characters lets you pick a length from 8 to 64, choose which character types to use and leave out look-alikes (l 1 I O 0). Passphrase strings together 3 to 6 words from a built-in list of 128 Romanian and English words, separated by -, . or _, with an optional two-digit number and optional random capitals. The "Generează și analizează" button makes a new one and drops it straight into the analyzer.

How the numbers work
E = L × log₂(R)
T = 2^(E−1) / 10^10

L is the length. R adds up 26 for lowercase, 26 for uppercase, 10 for digits and 32 for symbols, counting only the types the password actually uses. Anything that isn't a-z, A-Z or 0-9 (accented letters and emoji too) counts as a symbol. T is the average time for one GPU making 10 billion guesses per second; the E−1 is there because on average an attacker hits the password halfway through the search space.

For the effective entropy, a common password counts as 8 bits and a word from the generator's list as 7 bits (log₂ 128), plus one extra bit each for capitals or leetspeak. Sequences, keyboard runs, repeats and years get similarly small costs, and every character outside a pattern still counts as log₂(R). If two patterns overlap, the one that removes more entropy wins.

The rating thresholds, with the average time for one GPU in brackets: under 40 bits is very weak (about a minute), 40 to 55 is weak (up to roughly 3 weeks), 55 to 70 is medium (up to about 1,900 years), 70 to 85 is strong (up to about 61 million years) and anything above 85 is impenetrable.

The generator

All randomness comes from window.crypto.getRandomValues(); Math.random() isn't used anywhere. Characters and words are picked with rejection sampling, so there's no modulo bias and every option has exactly the same chance. In random mode each password is guaranteed to contain at least one character of every type you selected, and the entropy shown takes that into account exactly. When you analyze a password the generator just made, the analyzer uses the generator's real entropy instead of estimating it from the characters.

A word of warning about passphrases. The app assumes the attacker knows the word list, and with 128 words each word is worth only 7 bits. Four words plus a number comes to about 34.5 bits, and even six words with random capitals only reaches about 54.5. They're easy to remember, but weak against an offline attack. If you want to use them for anything real, replace WORDS with a big list such as EFF's Diceware list (7,776 words, almost 13 bits each). The bits per word update automatically from the length of the list.

Limits and privacy

The 10 billion guesses per second figure assumes a fast hash like MD5, NTLM or SHA-1 attacked offline. Sites that store passwords with bcrypt, scrypt or Argon2 are many orders of magnitude slower to attack, and a login form with rate limiting is slower still. The built-in dictionary is small, about 70 common passwords plus the 128 generator words, so a real word that isn't on it (Tr0ub4dor&3, for example) will score better than it deserves. All times are averages, not guarantees.

Nothing you type leaves the browser. The page sets a Content Security Policy with connect-src 'none', which stops its JavaScript from making any network requests. Nothing is written to localStorage, cookies or history. The last 50 generated passwords are kept in memory so the analyzer can recognize them, and they disappear when you close the tab. Hiding the password also masks the parts of it quoted in the warnings and in the pattern view.

Changing things

The values you'd most likely want to change are at the top of the script: GPU_RATE for the attack speed, LEVELS and LEVEL_EDGES for the rating thresholds and colors, WORDS for the passphrase list, COMMON_WORDS for the common passwords and KEYBOARD_ROWS for the keyboard patterns. If you load Tailwind or the fonts from somewhere else, update the CSP in the <head> too.

Built with plain HTML and JavaScript, Tailwind CSS v4 from its browser CDN, and the Atkinson Hyperlegible Next and Mono fonts. The Braille Institute designed those fonts to keep characters like l, 1, I, O and 0 easy to tell apart, which is handy when you're reading passwords.
