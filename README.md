# Minutes_counting
A program that obtains minutes and remaining seconds from seconds  


import java.util.Scanner;

public class SecondsToMinutes {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Enter seconds: ");
        int totalSeconds = scanner.nextInt();
        scanner.close();

        int minutes = totalSeconds / 60;
        int remainingSeconds = totalSeconds % 60;

        System.out.println(minutes + " minute(s) and " + remainingSeconds + " second(s)");
    }
}
