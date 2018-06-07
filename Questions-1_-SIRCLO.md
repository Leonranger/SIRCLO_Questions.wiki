[https://www.dropbox.com/s/h0g7pv7pwc4ovg8/Questions%201_SIRCLO.txt?dl=0]

(https://www.dropbox.com/s/h0g7pv7pwc4ovg8/Questions%201_SIRCLO.txt?dl=0)

import java.util.Scanner;

class NumberPattern9 {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Enter the number of rows: ");
        int base = scanner.nextInt();
        System.out.println();
        int num = 1;
        for (int b = base; b > 0; b--) {

            for (int a = b - 1; a > 0; a--) {
                System.out.print("1 ");
            }

            for (int c = num; c <= num; c++) {
                for (int d = 1; d <= c; d++) {
                    System.out.print(c + " ");
                }
                System.out.println();
            }
            num++;
        }
    }
}
