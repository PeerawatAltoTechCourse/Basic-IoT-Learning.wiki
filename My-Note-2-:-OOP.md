**Basic Components of OOP**


1.Class & Object

- Design class to be a stucture of object 

- Be Prototype of Object

- Such as first you create class named "Animal" , Then You can create objects like snake , lion , cow and so on from the "Animal" class 

- Or you create class named "Employee" , Then Then You can create objects like accountance , engineer , manager and so on from the "Animal" class

- OOP is made for Human's undertsanding

- object has 1.Attribute/data member and 2.behavior/method

- [ex] class : animal --> object : elephant --> 1.Atribute = name , weight , color , ... and 2.behavior = run , eat , sleep ... 

2.Encapsulation

3.Inheritance

4.Polymorphism

**Salary man Project**

https://github.com/PeerawatAltoTechCourse/SalarymanProject

1.Create a class with a function and an object under authority of the class 

<img width="685" alt="call a object to do a function of class " src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/cabb28e2-9688-4d36-9fe5-d9a9664c1c37">

"self" means we working with objects , see "attribute" to have self.name means we construct to do(action) something with object

we define "method" as function(def) in "class"

at 3rd line , we create "class" 

at 4th line , we see "a function" of "class" syntax 

at 5th line , I call its an action of the function

at 9th line , define an "object" named emp1 under authority of "class" named Employe

at 10th line ,use call 

2.Add attributes in the function/method "detail"

<img width="693" alt="attribute" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/f21656c7-a436-4520-bcc6-6f55c9cc5ca6">


- both 5th and 6th lines are [syntax] "attributes" I add in the function/method/behavior detail

- both 7th and 6th lines are [syntax] how to print string with an attribute


2.1 Parameters of function , defining attribute as the parameters and objects working with the parameter

<img width="456" alt="attribute2" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/b98e6caa-515e-431a-b005-5f6378488b8e">

- [syntax] def detail(self,name,salary) , we add parameters to () of the function

- the name and salary means you need to put them on to have successful using the function

- 5th,6th lines means attribute is a parameter we define in finction() 

- the attribute parameters name must be the same as parameter we put in the funtion() 

- and already define in the function() that authorized  the attributes 

- 12th-15th we put parameter info into the object that working by the function

- Now we can have employee info more than one 

3. Constructor

<img width="441" alt="constructor1" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/e01f6210-c231-4c87-8809-ba8f0201e3cd">

<img width="511" alt="constructor2" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/89085e23-b90d-4590-9ab8-6713616392e5">


- [syntax] at 3rd,4th line

- Constructor function will work when there's a creation of an object

- we can set default function of all objects by using constructor

- the constructor always automatic using

- you can create the objects with "the same function" by define the function in "constructor" , 

- so you don't have to define the function everytime you create an object

- See the function of constructor (3rd,4th) work on both created object (15th,17th)

3.1 Attribute on constructor

<img width="663" alt="constructor3" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/95aee1bd-5b1b-40ae-b405-645ff67f03c8">

- you can change attributes by going direct to that object follow with the qttribute you want to change

4. More Tools on Function

4.1 isinstance tool

<img width="526" alt="isinstance" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/cab07c9b-0b13-4ea3-a4bb-6eddb8695905">

- Using isinstance(obj,class)
 
- you can check if the object is a subset of the class 

4.2 dir tool


<img width="720" alt="dir" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/32b5f5c2-ec3c-448a-93d9-7c0b8631a91f">


- you can list attribute and method from the object 

- show what are the attributes and the methods to use for working 

4.3 class tool


<img width="419" alt="class" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/0665f8c4-88ed-4572-8d1b-86915cf5bcd1">

- check the class of the object 

5.encapsulation

5.1 Access Modifier 

<img width="367" alt="AccModi" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/18a7c627-e82e-402e-83d8-d12c17a1085e">

- Access modification is one topic of encapsulation (only concepts for human)

- Access modification has 3 levels , 1.public 2.protected 3.private

- 1.public : anyone can use the attribute and method to edit codes and do anything

- so must check what methods or attributes are public 

- If you want to encapsulate infomations , let's use "protected"

- 2.protected , add "_" to attributes and medthods  

- 3.private is the most stric way to encapsulate , can't never edit or change , add "__" to attributes and medthods

5.2 class variable

<img width="404" alt="class var" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/9c69155f-3ac3-42ac-ab21-ce382edb01e1">

- Instance varible is a variable used when there's a object created

- Class variable , there's no need to create an object to use the method (3rd & 4th line) 

- So you can write the class and get to the variable like line 22nd

6.Inheritance

<img width="452" alt="Inheritance" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/32e69dfb-2c69-47be-9d1d-22809a01ec86">

<img width="318" alt="Inheritance2" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/ebeb25d7-ac75-43f9-ab7c-5d5e4338be6c">

- Inheritance establishes an relationship between classes, where a subclass or child class inherits characteristics from its superclass or parent class. The subclass inherits all the non-private members (attributes and methods) of its superclass

- the left pic shows that the child class need the parameters because its a required parameter in a function of the parent class

-the right pic shows the syntax and the completed child class works

-after you created an object from child class , you can use attributes from parent class.

7.super

--what is super

- Accessing the superclass's methods: By using super(), you can call methods defined in the superclass, even if they have been overridden in the subclass. This allows you to **extend the functionality of the superclass while retaining its original behavior.**

-Initializing the superclass: When creating an instance of a subclass, you often want to initialize the attributes defined in both the subclass and the superclass. super() allows you to **invoke the superclass's __init__() method ** to ensure that its initialization code is executed along with the subclass's initialization code

-- Why do we have to use "super"?

<img width="412" alt="why we use super" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/f934692a-9121-49f5-866b-b99ac931c9e0">

- Ans. We don't want employee to submit the known department. Only want the name and salary

<img width="722" alt="super" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/be72f3b1-7620-4323-a7d0-b2586c5b56d0">


-In this example, the Employee class has an __init__() method and a show() method. The Accounting , Lawer , Programming class inherit from Employee and overrides the show() method. Ex. Inside the Accounting class's __init__() method, super().__init__(name,salary) is used to invoke the __init__() method of the superclass, to ensure that the name and salary attributes are initialized properly.

- We sent the dapartment name through super method to the parent class / Employee class 

- So you can use the __init__ method of the parent class to work with show() method

-Line 19th , 25th ,30th to Line 5th

8.Polymorphism

- It enables the use of a single interface or method to represent multiple related objects

- Providing flexibility and extensibility in code design

8.1 Method Overloading: Method overloading refers to defining multiple methods in a class with the same name but different parameter lists.(python not support)

<img width="805" alt="polyOverload" src="https://github.com/PeerawatAltoTechCourse/Test/assets/132571902/7088a6b1-9bb4-4654-a5c0-4c854d85b72f">

- overloading parameters in the function of different child function with the same parent class

- Each child class object , add more of its special/functional parameters , [Line 18 28 40]

- Add attribute which using that added parameters in the init function , [Line 20 30 31 42]

- Define show function/method which print about added ones [Line 21 32 43]

- And if you want to show everything , don't forget to "super" the show function from parent class [Line 22 33 44]

8.2 Method Overriding: Method overriding occurs when a child class defines a method with the same name as a method in its parent class





