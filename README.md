import random
import string

# Lots of 6-letter words (all lowercase)
WORDS_6 = [
    "planet","silver","castle","basket","kitten","jungle","orange","little","bottle","rocket",
    "pirate","friend","winter","summer","bridge","flower","yellow","purple","marble","camera",
    "pillow","coffee","shadow","forest","ticket","rabbit","guitar","screen","soccer","pocket",
    "throne","flight","energy","museum","cookie","stream","thirty","people","choose","random",
    "better","bright","animal","garden","gravel","market","mother","father","danger","carbon",
    "python","branch","commit","remote","status","pushes","issues","bitten","bubble","cactus",
    "frozen","charge","legend","wonder","glance","absent","simple","little","harden","origin",
    "choose","global","backup","target","search","signal","anchor","bishop","piracy","tunnel",
    "editor","valley","beyond","direct","legend","museum","potato","tomato","smooth","strike",
    "victor","silver","sudden","around","almost","became","before","people","really","should",
    "except","within","public","system","making","during","others","number","change","little",
    "thinks","second","always","school","family","follow","looked","common","rather","reason",
]

# Keep only valid 6-letter alphabetical words (safety filter)
WORDS_6 = [w.lower() for w in WORDS_6 if len(w) == 6 and w.isalpha()]

MAX_WRONG = 6  # classic-ish hangman attempts


def masked_word(secret: str, guessed: set[str]) -> str:
    return " ".join([ch if ch in guessed else "_" for ch in secret])


def letter_bank(used: set[str]) -> str:
    # "Blacks out" used letters by replacing them with underscores
    bank = []
    for ch in string.ascii_uppercase:
        bank.append("_" if ch.lower() in used else ch)
    return " ".join(bank)


def pick_secret() -> str:
    return random.choice(WORDS_6)


def play():
    secret = pick_secret()
    guessed_letters = set()
    wrong_letters = set()
    used_letters = set()

    print("\n=== HANGMAN (6-letter words) ===")
    print(f"You have {MAX_WRONG} wrong guesses.\n")

    while True:
        print("Word:       ", masked_word(secret, guessed_letters))
        print("Letter bank:", letter_bank(used_letters))
        print(f"Wrong used:  {', '.join(sorted(wrong_letters)).upper() if wrong_letters else '(none)'}")
        print(f"Remaining:  {MAX_WRONG - len(wrong_letters)}\n")

        # Win check
        if all(ch in guessed_letters for ch in secret):
            print(f"✅ You won! The word was: {secret.upper()}\n")
            break

        # Lose check
        if len(wrong_letters) >= MAX_WRONG:
            print(f"❌ You lost. The word was: {secret.upper()}\n")
            break

        guess = input("Guess a letter (or type 'quit'): ").strip().lower()

        if guess == "quit":
            print(f"Bye! The word was: {secret.upper()}\n")
            break

        if len(guess) != 1 or not guess.isalpha():
            print("Please enter ONE letter (A-Z).\n")
            continue

        if guess in used_letters:
            print("You already used that letter.\n")
            continue

        used_letters.add(guess)

        if guess in secret:
            guessed_letters.add(guess)
            print("Nice! That letter is in the word.\n")
        else:
            wrong_letters.add(guess)
            print("Nope — not in the word.\n")


if __name__ == "__main__":
    play()
