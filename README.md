import java.util.*;

// Employee class
class Employee {
    String name;
    int age;
    double salary;

    // Constructor
    public Employee(String name, int age, double salary) {
        this.name = name;
        this.age = age;
        this.salary = salary;
    }

    // toString for easy display
    @Override
    public String toString() {
        return "Employee{name='" + name + "', age=" + age + ", salary=" + salary + "}";
    }
}

public class EmployeeSorting {
    public static void main(String[] args) {
        // Step 3: Store employees in ArrayList
        List<Employee> employees = new ArrayList<>();
        employees.add(new Employee("John", 28, 45000));
        employees.add(new Employee("Alice", 24, 55000));
        employees.add(new Employee("Bob", 30, 40000));
        employees.add(new Employee("David", 26, 55000));

        // Step 4: Sort by salary in descending order
        Collections.sort(employees, new Comparator<Employee>() {
            @Override
            public int compare(Employee e1, Employee e2) {
                return Double.compare(e2.salary, e1.salary); // Descending
            }
        });

        System.out.println("Sorted by Salary (Descending):");
        for (Employee e : employees) {
            System.out.println(e);
        }

        // Step 5: Sort by name in ascending order
        Collections.sort(employees, new Comparator<Employee>() {
            @Override
            public int compare(Employee e1, Employee e2) {
                return e1.name.compareToIgnoreCase(e2.name); // Ascending
            }
        });

        System.out.println("\nSorted by Name (Ascending):");
        for (Employee e : employees) {
            System.out.println(e);
        }
    }
}
