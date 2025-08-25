# String-Input-and-Processing
Creating a program that takes user input and processes it using various string methods.
import java.util.Scanner;

    public class StringMethods {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // User input
        System.out.print("Enter your full name (First Last): ");
        String fullName = scanner.nextLine();

        System.out.print("Enter your favorite programming language: ");
        String favLang = scanner.nextLine();

        System.out.print("Enter a sentence about your programming experience: ");
        String sentence = scanner.nextLine();

        // Extract first and last name
        String[] nameParts = fullName.split(" ");
        String firstName = nameParts[0];
        String lastName = nameParts.length > 1 ? nameParts[1] : "";

        // Count characters excluding spaces
        int charCount = sentence.replace(" ", "").length();

        // Convert language to uppercase
        String langUpper = favLang.toUpperCase();

        // Display summary
        System.out.println("\n--- Summary ---");
        System.out.println("First Name: " + firstName);
        System.out.println("Last Name: " + lastName);
        System.out.println("Favorite Language: " + langUpper);
        System.out.println("Sentence character count (no spaces): " + charCount);

        scanner.close();
    }
    }
