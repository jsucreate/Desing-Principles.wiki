> > 
***
# Object-oriented programming
## **Desing** ##
***
## Why do we need to design? ##

The only consistent thing about software is: It changes. Many times because of client requirement, many time technology changes, so because of changes the software will change, It is never going to happen that you will create a software or web application and it is not going to change, So designers or developer have to accommodate future changes while they are creating the present-day software so keeping that in mind you have to write your object-oriented code.

So all the design philosophy is base on three things

1. DRY - Don’t repeat yourself.
2. Divide and Conquer.
3. Expect changes.


## DRY ##
Eq: I am a lazy programmer and I don’t care about extracting out the components, I just keep on duplicate code whenever, wherever I need. And a common piece of code exists on like five different places and now that code needs to be changed so I will have to change it at all five places.  Instead of it, If I would keep the code in a single place so It will need to change only one place. Don’t repeat yourself otherwise you may be in trouble in future

## Divide and conquer ##
when your code or files are getting bigger, think about divide and conquer. It is very hard to change in big file, If you keep files small and then It will be very easy to understand, change and maintain.

## Expect changes ##
Above two thing are driven by one thing that is CHANGE, code is going to change time to time according to the application requirement. You are going to add more code and functionality, you are going to remove some functionality.

So it’s like to make a coding or design habits habit, that your code is going to change in future and you have to accommodate the changes without affecting existing functionality.


# SOLID

## What is SOLID? ##
S.O.L.I.D ist he first five object-oriented design(OOD) principles by Robert C. Martin, popularly known as Uncle Bob. These principles, when combined together, make it easy for a programmer to develop software that is easy to maintain and extend.

## Why do we use solid principles? ##
Keeping your methods short and of singular purpose brings clarity and ease of maintainability to your software.

## S - Single responsibility ##
A class should have one, and only one reason to change, means that Class should have a single responsibility and thus only a single reason to change

You may have heard the quote: “Do one thing and do it well.''
This refers to the single responsibility principle.
 
Let’s do an example of how to write a piece of code that violates this principle

> class Member

>    {

>        public function save() {}

>        public function get() {}

>        public makeBooking() { }

>    }

The above example violates the single responsibility principle because method makeBooking is not the responsibility of the Member class, It should be responsible for the booking class. It should be a separate class to make a booking because in future if the change happens in the booking class you need to change the Member class, so there is no reason to change the Member class if booking method is changed. The correct example is


> class Member

>    {

>        public function save() {}

>        public function get() {}  
  
>    }

***

> class Booking

>    {

>        public makeBooking() { }

>    }

## O - open for extensions close for modification ##
This principle is designed so software entities (classes, modules, functions, etc.) should be open for extension, but closed for modification.

It reduces the chances of editing the same piece of code again and again. It is very helpful in cases when the requirements may keep getting added in the future.
 
For example, an authentication module which requires users with just username and password on your website to login. You code a login module and perform login for that user.
 
However, you may now want the users to be able to login using Google, Facebook or other platforms, where they have already logged in and they bring with them a custom access token with which they can login. Now you have to put checks on what kind of user is that and based on that, you proceed to write the login logic.

> Class LoginModule {

>     Public login ($user) {

>         if ($user instanceof normalUser) {

>             $this->authenicateNormalUser($user);

>         } else if ($user instanceof thirdPartyUser) {

>             $this->authenicateNormalUser($user);

>     } 

> }
 
But this clearly will make a code rot if tomorrow there is another set of users to be logged in, using another mechanism. Nobody would want to modify the code that is already written for a crucial functionality like login. So instead of doing this, we can write the code in such a manner so in future we don’t need to modify the existing code.
 
> interface loginInterface {

>     public function authenticat($user);

> }


***

> class normalUser implement loginInterface {

>     public function authenticate($user) {

>         //logic for normal user

>     }

> }


***

> class thirdPartyUser implement loginInterface {

>     public function authenticate($user) {

>         //logic for third party user

>     }

> }


***

> Class LoginModule extends  normalUser {

>     Public login (loginInterface $user) {

>         $user->authenticate($user);

>     } 

> }

## L - Liskov Substitution Principle ##
his leads us to the definition given by Robert C. Martin:
Subtypes must be substitutable for their base types.
Child class must provide the functionality without any kind of error or exception and the functionality should be meaningful
 
As simple as that, a subclass should override the parent class' methods in a way that does not break functionality from a client's point of view. Here is a simple example to demonstrate the concept.
 
Violating the Liskov substitution principle
>

> Class parent {

>     public function fire() {

>         // I can fire.

>     }

> }
 
***
>

> Class child1 extends parent {

>    public function fire() {

>         // I can fire.

>     }

> }
 
***

>

> Class child2 extends parent {

>    public function fire() {

>         // Exception 

>            Or

>         //  I don’t know how to fire.

>            Or

>         // I know how to make tea

>     }

> }
 
The example above the child1 can provide the functionality to fire so he is the substitute of his parent class, but child2 throwing an exception or not providing meaningful functionality. So it is violating the Liskov substitute principle


## I - Interface segregation principle ##
Any client should not be forced to implement any interface which is irrelevant to it.

Don’t make FAT Interfaces. i.e. Classes don’t have to override extra agreements that are not needed for that Class simply because it is there in the interface

ISP is intended to keep a system decoupled and thus easier to refactor, change and redeploy. A system may become so coupled at multiple levels that it is no longer possible to make a change in one place without necessitating many additional changes. Using an interface or an abstract class can prevent this side effect.

Example

> interface Vehicle { 

>     public function startEngine();

>     public function powerBreak();

>     public function normalBreak();

> }

***

> class Car implements Vehicle { 

>     public function startEngine() {

>         echo 'Car start';

>     }

>     public function powerBreak() {

>         echo 'Stop start';

>     }

>     public function normalBreak() {

>         echo 'Do nothing';

>     } 

> }

***

> class electricBus implements Vehicle { 

>     public function startEngine() {
>         echo 'Bus start';
>     }

>     public function powerBreak() {
>         echo 'Do nothing';
>     }

>     public function normalBreak() {
>         echo 'Bus stop';
>     }

> }



normalBreak function in Car class doing nothing and similarly powerBreak function in the electricBus doing nothing, so how we can resolve this problem. We use an interface to avoid this kind of problem. 
In such a situation interface should be segregated in the different interface like.
 

> interface engine {
>
>     public function startEngine();
>
> }

> interface normalBrk {
>
>     public function normalBreak();
>
> }

> interface powerBrk {
>
>     public function powerBreak();
>
> }


***

> class Car implements engine, powerBrk  { 

>     public function startEngine() {
>         echo 'Car start';
>     }

>     public function powerBreak() {
>         echo 'Stop start';
>     } 
> }

***

> class ElectricBus implements engine, normalBrk { 

>     public function startEngine() {
>         echo 'Bus start';
>     }

>     public function normalBreak() {
>         echo 'Bus stop';
>     }

> }

## D - Dependency Inversion Principle ##
The dependency inversion principle refers to a specific form of decoupling software modules.
high-level modules independent of the low-level module implementation details.
High-level modules should not depend on low-level modules. Both should depend on abstractions.
Abstractions should not depend on details. Details should depend on abstractions.
Violating the DIP

Below is an example of the SendWelcomeMessage class that accepts an instance of the Mailer class in its constructor as an injected dependency. This is a violation of the Dependency Inversion Principle as the method is relying upon a concretion rather than an abstraction.

> class Mailer
> {

>     // Methods for a Mailer class

> }

***

> class SendWelcomeMessage
> {

>     private $mailer;
>     public function __construct(Mailer $mailer)
>     {
>         $this->mailer = $mailer;
>     }

> }

## Abiding by the DIP

To refactor this code in a way that abides by the Dependency Inversion Principle, you would have to extract the common methods that make a Mailer class. To keep things simple, we will extract a method called send, so that every instance of the MailerInterface contract can send something.

interface MailerInterface
{
    public function send();
}

***

> class SmtpMailer implements MailerInterface
> {

>     public function send()
>     {
>         // Send an email via SMTP
>     }

> }

***

> class SendSlackMailer implements MailerInterface
> {

>     public function send()
>     {
>         // Send a message via Slack
>     }

> }

***

> class SendWelcomeMessage
> {
>     private $mailer;

>     public function __construct(MailerInterface $mailer)
>     {
>         $this->mailer = $mailer;
>     }

> }

As you can see from the above, we can now create any kind of MailerInterface and it will still work exactly as we would expect because it implements the send method like our contract requires.


