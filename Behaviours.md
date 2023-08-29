# Behaviours

The `Behaviour` interface in ES4J acts as the focal point for command handling within an aggregate. Essentially, it processes incoming commands, validates them, and generates a list of events (or `eventTypes`) that should be applied to the aggregate. Additionally, the `Behaviour` interface allows you to specify user authorization roles necessary for the command execution.

## Interface Definition

The `Behaviour` interface uses Java generics for flexibility, accommodating any types that adhere to the `Aggregate` and `Command` interfaces.

```java
public interface Behaviour<T extends Aggregate, C extends Command> {
  // method definitions
}
```

### Method Definitions

#### `process`

The `process` method takes in the current state of an aggregate (`T state`) and a command (`C command`). It's the method where the business logic to validate and process the command resides. The outcome of this method is a list of events that encapsulate the changes to be made to the aggregate.

```java
List<Event> process(T state, C command);
```

**Parameters:**

- `state`: The current state of the aggregate.
- `command`: The command object to be processed.

**Returns:**

- A list of events (`List<Event>`) to be applied to the aggregate.

#### `requiredRoles`

This method retrieves the list of user roles required to execute the provided command. By default, it returns an empty list, meaning that no special authorization is required to execute the command unless overridden.

```java
default List<String> requiredRoles() {
  return Collections.emptyList();
}
```

**Returns:**

- A list of roles required for executing the command. Default is an empty list.

## Example Implementation

An example implementation for a `ShoppingCartBehaviour` could look like:

```java
public class ShoppingCartBehaviour implements Behaviour<ShoppingCartAggregate, ShoppingCartCommand> {

  @Override
  public List<Event> process(ShoppingCartAggregate state, ShoppingCartCommand command) {
    // Business logic to process command and generate events
  }

  @Override
  public List<String> requiredRoles() {
    return Arrays.asList("USER", "ADMIN");
  }
}
```

In this example, `ShoppingCartBehaviour` specifies that it can handle `ShoppingCartCommand` objects for `ShoppingCartAggregate` aggregates. It also requires the roles "USER" or "ADMIN" to execute the commands.

## Importance of Behaviour in ES4J

Implementing the `Behaviour` interface is crucial for enforcing business rules and permissions in your domain. It is an abstraction that encapsulates the rules for what can and cannot be done to an aggregate. Coupled with Aggregators, Behaviours form a comprehensive solution for dealing with command processing, event generation, and state mutation in a secure and maintainable way.

By adhering to this interface, your command-handling components become effortlessly compatible with ES4J's robust event sourcing capabilities, allowing for secure and role-based command execution.