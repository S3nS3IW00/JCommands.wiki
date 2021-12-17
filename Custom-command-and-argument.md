In the following example we will creating a custom command with a custom argument that will be converted to a custom type with a custom converter.

## Creating step by step
Our command will be a [`PrivateCommand`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/type/PrivateCommand.html) and its argument will expect some personal data like name and age, and its result will be a `Person` that contains these data.

### 1. Create the result class
```java
public class Person {

    private final String firstName, lastName, dateOfBirth;
    private final int age;

    public Person(String firstName, String lastName, int age, String dateOfBirth) {
        this.firstName = firstName;
        this.lastName = lastName;
        this.age = age;
        this.dateOfBirth = dateOfBirth;
    }

    public String getFirstName() {
        return firstName;
    }

    public String getLastName() {
        return lastName;
    }

    public int getAge() {
        return age;
    }

    public String getDateOfBirth() {
        return dateOfBirth;
    }
}
```
### 2. Create converter
```java
public class PersonConverter implements ArgumentResultConverter {

    @Override
    public Object convertTo(Object value) {
        // value's format = firstname,lastname,age,dateofbirth
        String[] split = String.valueOf(value).split(",");
        return new Person(split[0], split[1], Integer.parseInt(split[2]), split[3]);
    }
}
```
### 3. Create argument
```java
public class PersonArgument extends ValueArgument {

    public PersonArgument(String name, String description) {
        // format: firstname,lastname,age,dateofbirth
        super(name, description, SlashCommandOptionType.STRING, Person.class);
        validate("([A-Z][a-z]{1,16}),([A-Z][a-z]{1,16}),([0-9]|[1-9][0-9]),(\\d\\d\\d\\d-\\d\\d-\\d\\d)");
    }

}
```
### 4. Create command with action listener
```java
public class PersonCommand extends ServerCommand implements CommandActionListener {

    public PersonCommand() {
        super("person", "Represents a person"); // Default constructor with the command's name and description as parameter
        addArgument(new PersonArgument("data", "firstname,lastname,age,dateofbirth(YYYY-MM-DD)"));
        setAction(this); // Set this class itself as action listener
    }

    @Override
    public void onCommand(User sender, ArgumentResult[] args, CommandResponder responder) {
        Person person = args[0].get();

        // Send back something that proves that this is working well
        responder.respondNow()
                .setContent("Firstname: " + person.getFirstName() + "\nLastname: " + person.getLastName() + "\nAge: " + person.getAge() + "\nDate of birth: " + person.getDateOfBirth())
                .respond();
    }
}
```
### 5. Register the converter and the command
```java
CommandHandler.registerArgumentConverter(Person.class, new PersonConverter());
CommandHandler.registerCommand(new PersonCommand());
```
### 6. Ready to go! Testing
![Person command in action](https://imgur.com/sKjnzA2.png)
![Person command in action](https://imgur.com/undefined.png)