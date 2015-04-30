## Assignment

Apply design patterns to how your application handles logins so that the authentication mechanism
can change without affecting your code.

To do this exercise, create a **branch** or **fork** of your eXceedVote project.
This is an experiment, so don't work on the master branch.

### Identify the Responsibility to Reassign

Most codes have a route to handle logins (from a Form) something like this:
```
GET    /login                     controllers.Application.login()
POST   /authenticate              controllers.Application.authenticate()
```
When the user submits (POSTs) the login view it invokes `Application.authenticate()` which does this:
```java
public static Result authenticate( ) {
    Form<Login> loginForm = Form.form(Login.class);
    loginForm = loginForm.bindFromRequest();
    if (loginForm.hasErrors()) {
         return badRequest(views.html.login.render(loginForm));
    }

    Login data = loginForm.get();
    // authenticate the username using password
    // if this fails it returns null
    User user = User.authenticate( data.username, data.password);
    if (user == null) {
        flash("error", "Username or password incorrect.");
        return badRequest(views.login.render(loginForm));
    }
    // success! Create a session for this user.
    . . .
}
```
In this code, the responsibility for authenticating users is handled by the `User` class.

1. To enable the implementation to change, let's reassign the responsibility to a new class
named `Authenticator`:
```java
public class Authenticator {
    public User authenticate(String username, String password);
    . . .
}
```

**QUESTION:** What design principles (GRASP or other) are being used here?

2. Just reassigning the job to `Authenticator` doesn't help much. We need a way to vary the authenticator.
```java
// in Application.authenticate (controller)...
   Authenticator auth = new Authenticator();
   User user = auth.authenticate(username, password);
   if (user == null) ...
```

A good mechanism for this is a _Factory Method_.  The usage in our `Application` controller will look something like this:
```java
    User user = Authenticator.getInstance().authenticate( username, password);
```
In this case `Authenticator.getInstance()` is the factory method.  It doesn't actually create an Authenticator, but creates a subclass of Authenticator.

For design practice, let's define 2 subclasses:

`DatabaseAuthenticator` - authenticate using username and password from database table.  
`ImapAuthenticator` - authenticate using IMAP (such as KU Mail server)  

**EXERCISE:**   
1. Draw a class diagram of this.  
2. We only need one Authenticator in the application.  How would you ensure this?

**QUESTION:**
Calling `Authenticator.getInstance().authenticate(name,passwd)` adds an extra layer of method calls,
compared to the original way:  `User.authenticate(name,passwd)`.  What GRASP Principle is this?

3. Write the code for Authenticator and DatabaseAuthenticator.  In Authenticator you can always create a Database authenticator for now:
```java
public abstract class Authenticator {

    public static Authenticator getInstance() {
//TODO make this a singleton
        return new DatabaseAuthenticator();
    }

    /** authenticate user */
    public abstract User authenticate(String username, String password);
}
```

4. Now we are always creating a DatabaseAuthenticator, which is not very flexible.  How can you apply **Protected Variations** so you can easily change the type of concrete Authenticator to something else?

#### Play Syntax
To access a configuration proerty value from your application `conf/application.conf` file, you can write:
```java
String value = play.Play.application().configuration().getString("key name");
```
For example, if you define a property:
```
# in application.conf
exceed.authenticator=util.DatabaseAuthenticator
```
then you can write:
```java
String authclass = play.Play.application().configuration().getString("exceed.authenticator");
```

#### Dynamic Class Loading in Java
To dynamically load and instantiate a class in Java, you can write:
```java
Date date = (Date) Class.forName("java.util.Date").newInstance();
```
This creates a new Date object (not very useful since Date is part of the JDK).
This can throw several exceptions that you must catch.

Use this approach to dynamically create an Authenticator.

