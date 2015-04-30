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

public class Authenticator {
    public User authenticate(String username, String password);
    . . .
}

**QUESTION:** What design principles (GRASP or other) are being used here?

2. Just reassigning the job to `Authenticator` doesn't help much. We need a way to vary the authenticator.
A good mechanism for this is a _Factory Method_.  The usage in our `Application` controller will look something like this:
```java
    User user = Authenticator.getInstance().authenticate( username, password);
```
In this case `Authenticator.getInstance()` is the factory method.  It doesn't actually create an Authenticator, but creates a subclass of Authenticator.


