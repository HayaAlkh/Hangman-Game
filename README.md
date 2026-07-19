import java.util.Random;
import java.util.Scanner;

 class Hangman {
    private String[] words = {"apple", "banana", "cherry", "date", "elderberry"}; // Add more words as needed
    private char[] hiddenWord;
    private char[] guessedWord;
    private Scanner input = new Scanner(System.in);

    private int indexOf(char c) {
        for (int i = 0; i < hiddenWord.length; i++) {
            if (hiddenWord[i] == c) {
                return i;
            }
        }
        return -1;
    }

    private void setCharAt(int i, char c, char[] arr) {
        arr[i] = c;
    }

    private String pickWord() {
        Random random = new Random();
        return words[random.nextInt(words.length)];
    }

    private char[] copyStringToArray(String s) {
        return s.toCharArray();
    }

    private void printWord(char[] word) {
        for (char c : word) {
            System.out.print(c);
        }
        System.out.println();
    }

    private boolean isComplete(char[] word) {
        for (char c : word) {
            if (c == '*') {
                return false;
            }
        }
        return true;
    }

    private void playOneRound() {
        String word = pickWord();
        hiddenWord = copyStringToArray(word);
        guessedWord = new char[word.length()];
        for (int i = 0; i < guessedWord.length; i++) {
            guessedWord[i] = '*';
        }

        int misses = 0;
        while (!isComplete(guessedWord)) {
            printWord(guessedWord);
            System.out.print("Enter a letter: ");
            char guess = input.nextLine().charAt(0);

            int index = indexOf(guess);
            if (index == -1) {
                misses++;
            } else {
                while (index != -1) {
                    setCharAt(index, guess, guessedWord);
                    setCharAt(index, '$', hiddenWord);
                    index = indexOf(guess);
                }
            }
        }

        printWord(guessedWord);
        System.out.println("Misses: " + misses);
    }

    public void play() {
        String playAgain = "";
        do {
            playOneRound();
            System.out.print("Do you want to play again? (Y/N): ");
            playAgain = input.nextLine();
        } while (playAgain.equalsIgnoreCase("Y"));
    }

    public String[] getWords() {
        return words;
    }

    public char[] getHiddenWord() {
        return hiddenWord;
    }
}

public class Main {
    public static void main(String[] args) {
        Hangman hangman = new Hangman();
        hangman.play();
    }
}
