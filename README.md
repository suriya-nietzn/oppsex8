1.import java.util.Scanner; 
 
 	 
class WordThread implements Runnable { 
    private String text; 
 
    public WordThread(String text) { 
        this.text = text; 
    } 
 
    public void run() { 
        String[] words = text.split("\\s+"); 
                 try {             for (String word : words) { 
                System.out.println("Word: " + word); 
                Thread.sleep(2000);  
            } 
        } catch (InterruptedException e) { 
            System.out.println("Word thread interrupted."); 
        } 
    } 
} 
 
class VowelThread implements Runnable { 
    private String text; 
 
 
    public VowelThread(String text) { 
        this.text = text; 
    } 
    public void run() { 
        try {             for (char c : text.toCharArray()) {                 char lowerC = Character.toLowerCase(c);                 if (lowerC == 'a' || lowerC == 'e' || lowerC == 'i' || lowerC == 'o' || lowerC == 'u') { 
                    System.out.println("Vowel: " + c); 
                    Thread.sleep(2000); 
                } 
            } 
        } catch (InterruptedException e) { 
            System.out.println("Vowel thread interrupted."); 
        } 
    } 
} 
 
public class Question1 {     public static void main(String[] args) { 
        Scanner scanner = new Scanner(System.in); 
        System.out.println("Enter a paragraph of text:"); 
        String paragraph = scanner.nextLine(); 
 
 
        Runnable wordTask = new WordThread(paragraph); 
        Runnable vowelTask = new VowelThread(paragraph); 
        Thread t1 = new Thread(wordTask);         Thread t2 = new Thread(vowelTask); 
        t1.start();         t2.start();         scanner.close(); 
    } 
}
2.import java.util.Scanner; 
 
class EvenThread extends Thread {     private int[] numbers; 
 
    public EvenThread(int[] numbers) {         this.numbers = numbers; 
    } 
 
    public void run() { 
        try {             for (int num : numbers) {                 if (num % 2 == 0) { 
                    System.out.println("Even: " + num); 
 
                    Thread.sleep(2000); 
                } 
            } 
        } catch (InterruptedException e) { 
            System.out.println("Even thread interrupted."); 
        } 
    } 
} 
 
class OddThread extends Thread {     private int[] numbers; 
 
    public OddThread(int[] numbers) {         this.numbers = numbers; 
    } 
 
    public void run() { 
        try {             for (int num : numbers) {                 if (num % 2 != 0) { 
                    System.out.println("Odd: " + num); 
                    Thread.sleep(2000); 
                } 
            } 
 
        } catch (InterruptedException e) { 
            System.out.println("Odd thread interrupted."); 
        } 
    } 
} 
 
public class Question2 {     public static void main(String[] args) {         Scanner scanner = new Scanner(System.in);         int[] numbers = new int[10]; 
 
        System.out.println("Enter 10 numbers:");         for (int i = 0; i < 10; i++) { 
            System.out.print("Enter number " + (i + 1) + ": ");             numbers[i] = scanner.nextInt(); 
        } 
 
        Thread t1 = new EvenThread(numbers); 
        Thread t2 = new OddThread(numbers); 
         t1.start();         t2.start();         scanner.close(); 
    } 
 
} 
3.import java.util.Scanner; 
 
class TableThread implements Runnable {     private int number; 
 
    public TableThread(int number) {         this.number = number; 
    } 
 
    public void run() { 
        try {             for (int i = 1; i <= 10; i++) { 
                System.out.println("Table: " + number + " x " + i + " = " + (number * i));                 Thread.sleep(2000); 
            } 
        } catch (InterruptedException e) { 
            System.out.println("Table thread interrupted."); 
        } 
    } 
} 
 
class DivisorThread implements Runnable { 
 
    private int number; 
 
    public DivisorThread(int number) {         this.number = number; 
    } 
 
    public void run() { 
        try {             for (int i = 1; i <= number; i++) {                 if (number % i == 0) { 
                    System.out.println("Divisor: " + i); 
                    Thread.sleep(2000); 
                } 
            } 
        } catch (InterruptedException e) { 
            System.out.println("Divisor thread interrupted."); 
        } 
    } 
} 
 
public class Question3 {     public static void main(String[] args) { 
        Scanner scanner = new Scanner(System.in); 
        System.out.println("Enter a single number:"); 
 
 
        int number = scanner.nextInt(); 
 
        Runnable tableTask = new TableThread(number); 
        Runnable divisorTask = new DivisorThread(number); 
 
        Thread t1 = new Thread(tableTask); 
        Thread t2 = new Thread(divisorTask); 
         t1.start();         t2.start();         scanner.close(); 
    } 
} 
