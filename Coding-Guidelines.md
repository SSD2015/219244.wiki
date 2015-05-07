Here are some vary common coding guidelines, which you can find many places on the web.
They are given in books like _Code Complete, 2nd Edn_ and _Clean Code_.

## Use Named Constants, Not Literals 
Also known as: _No Magic Numbers_

In a controller class, one project has:
```java
    @Security.Authenticated(Secured.class)
    public static Result showRateResult() {
        int currentUserID = Integer.parseInt(session().get("userID"));
        User currentUser = User.find.byId( currentUserID );

        if(currentUser.projectId == 99 ) {
            List<Project> projects = Project.find.all();
            List<RatingCriteria> criteria = RatingCriteria.find.all();
            MultiKeyMap result = RatingRecord.summarize();
```
You can improve this code by instroducing named constants:
```java
public interface ExceedConstants {
    public static final int ADMIN_GROUP = 99;
    public static final String SESSION_KEY = "userID";
```
and then in the code:
```java
import static util.ExceedConstants;
...
    @Security.Authenticated(Secured.class)
    public static Result showRateResult() {
        int currentUserID = Integer.parseInt(session().get(SESSION_KEY));
        User currentUser = User.find.byId( currentUserID );

        if(currentUser.projectId == ADMIN_GROUP ) {
            List<Project> projects = Project.find.all();
```
You should remove the constant literals **everywhere**, not just this class.
Use the IDE **refactoring** command to find all occurrences.  Then use `grep` to verify
that you really eliminated them all.

Using `projectId` in this way is hacky.  Better to apply the _Player-Role Pattern_
that is used in the JAAS framework (and every other authorization framework)
and introduced earlier:
```java
        if( currentUser.hasRole(Roles.ADMIN) ) {
            List<Project> projects = Project.find.all();
```