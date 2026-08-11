# Activity-1-BASIC-MATH-WITH-CONDITION

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        System.out.print("Enter your first number: ");
        double num1 = input.nextDouble();

        System.out.print("Enter your second number: ");
        double num2 = input.nextDouble();

        // Arithmetic Process
        double sum = num1 + num2;

        System.out.println("Sum: " + sum);

        // If-Else Condition
        if (sum >= 100) {
            System.out.println("The sum is greater than or equal to 100.");
        } else {
            System.out.println("The sum is less than 100.");
        }

        input.close();
    }
}
