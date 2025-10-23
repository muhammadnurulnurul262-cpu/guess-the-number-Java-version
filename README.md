# guess-the-number-Java-version
This project is a simple Number Guessing Game written in Java. However, it sometimes cannot be read or recognized properly by the computer. If you can fix the issue or want to further develop it, please feel free to do so. Thank you for your contribution and help! 🙏
This project is a simple Number Guessing Game written in Java.



import java.util.Scanner;
import java.util.Random;

public class tebakAngka {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        Random random = new Random();
        int angkaTebakan = random.nextInt(100) + 1; // Angka antara 1-100
        int percobaan = 0;
        int tebakan = 0;

        System.out.println("Selamat datang di permainan Tebak Angka!");
        System.out.println("Saya telah memilih sebuah angka antara 1 hingga 100.");
        System.out.println("Coba tebak angkanya!");

        while (tebakan != angkaTebakan) {
            System.out.print("Masukkan tebakan Anda: ");
            tebakan = scanner.nextInt();
            percobaan++;

            if (tebakan < angkaTebakan) {
                System.out.println("Terlalu rendah! Coba lagi.");
            } else if (tebakan > angkaTebakan) {
                System.out.println("Terlalu tinggi! Coba lagi.");
            } else {
                System.out.println("Selamat! Anda menebak angkanya dengan benar dalam " + percobaan + " percobaan.");
            }
        }

        scanner.close();
    }
}
