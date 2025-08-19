# Abstract-and-interface
abstract class Animal {
    abstract void makeSound();  // abstract method, no body
    void sleep() {
        System.out.println("Sleeping...");
    }
}

class Dog extends Animal {
    void makeSound() {
        System.out.println("Bark!");
    }
}



abstract class Animal {
    abstract void makeSound();  // abstract method, no body
    void sleep() {
        System.out.println("Sleeping...");
    }
}

class Dog extends Animal {
    void makeSound() {
        System.out.println("Bark!");
    }
}

#Encaptulation
class Person {
    // Step 1: Private variables (data hiding)
    private String name;
    private int age;

    // Step 2: Public getters and setters (controlled access)
    public String getName() {
        return name;
    }

    public void setName(String newName) {
        name = newName;
    }

    public int getAge() {
        return age;
    }

    public void setAge(int newAge) {
        if(newAge > 0) {
            age = newAge;
        } else {
            System.out.println("Age must be positive.");
        }
    }
}
public class Main {
    public static void main(String[] args) {
        Person p = new Person();

        // Step 3: Set data using methods
        p.setName("John");
        p.setAge(25);

        // Step 4: Get data using methods
        System.out.println("Name: " + p.getName()); // Output: John
        System.out.println("Age: " + p.getAge());   // Output: 25
    }
}
