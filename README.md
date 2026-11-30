# To-Do-List-Application
import java.util.*;

public class ToDoList {
    public static void main(String[] args) {
        ArrayList<String> tasks = new ArrayList<>();
        Scanner sc = new Scanner(System.in);
        int choice;
        do {
            System.out.println("\n1.Add 2.View 3.Remove 4.Exit");
            choice = sc.nextInt();
            sc.nextLine();
            if (choice == 1) {
                System.out.print("Enter task: ");
                tasks.add(sc.nextLine());
            } else if (choice == 2) {
                for (int i = 0; i < tasks.size(); i++)
                    System.out.println((i + 1) + ". " + tasks.get(i));
            } else if (choice == 3) {
                System.out.print("Task number: ");
                tasks.remove(sc.nextInt() - 1);
            }
        } while (choice != 4);
    }
}
