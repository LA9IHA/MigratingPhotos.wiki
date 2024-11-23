# Python Primer

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerbw.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratec.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainbw.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## Python on the Piwigo Server

If have followed the installation instructions for Linux or Raspberry Pi, you have Python version 3 installed.

Python is a modern programming language with a large user pool and therefore lots of modules and add ons.

You can download Python from https://www.python.org Before you jump over there, you should check on your computer if you allready have it. Start the command window or terminal and type
```
python3 --version
```
That will give you a response on which Python version you have installed. Latest version at the time of writing is 3.12.4 but new versions are released regularly.

You write a Python program in a text editor, for example notepad or similar. On the Raspberry Pi you can use the Thonny package that is installed by default.

### Loop and print
Her is an example on a Python program:
```
m = 0 # Assign the value 0 to the variable max
 for i in range (5): # Loop through every integer in number series 0 to 5
    if (i >m):       # Check if i, the loop index is largest so far
        m = i        # Store the largest value
        print ('Record :', m)  # Print max number
print ('Finished')
```	
A couple of points worth noting:
* A line ending with : means that a new section will follow
* A line in a new section is indented with a tab to the rigth
* When a line without the indent tab, the section is finished
* The hash, # means everything to the right is a comment for the benefit of the reader. It does not affect the program itself
* There is a difference between = and ==. a = 1 means the value a is assigned the value 1. a == 1 will check if a equals 1

Save the program above as a file test1.py and run it with the command
```
python3 test1.py
```
### Variables

A variable is used throughout the program to present a value of some type. The value can be a string:
```
s = 'What do you get if you devide the circumference with the diameter'
```
An integer is declared and defined like this:
```
i = 12
```
While a real number could be like this
```
r = 3.1415
```
Then we can do arithemtics
```
res = i * r
```
Or you could print it to the user like this:
```
print (s, ', Answer: ', r)
```
### Array and lists

A set of values can be collected in a list or array:
```
birds = ['Sparrow', 'Seagull', 'Eagle']
```
Then you can print the bird at a defined location in the list, for example 1:
```
print (birds[1])
```
Of course you can also print all the content of the list:
```
for bird in birds:
  print(bird)
```
This loop pics out one element at the time from the list birds. The element is assigned to the value bird, singular of the plural birds.

## Procedures and functions

A procedure is a set of code lines that perform a given task. If the procedure returns a value, it is called a function. Here is an example of a function:
```
def printNow():
  from datetime import date
  today = str(date.today())
  print(today)
 
printNow()
```
When Python executes, it will read the procedure but not do anything. As it gets to the command below the procedure, printNow() it executes this and then go on to execute the content of the procedure.

If you have troubles to run this you need to visit the paragraph on Modules installation.

You can now continue with passing a parameter to the function:
```
def printNow(me):
  from datetime import date
  today = str(date.today())
  print('Dear ', me, ', todays date is ', today)

printNow('Alfrondso')
```
To make a function, we can return the date from the function like this:
```
def printNow(me):
  from datetime import date
  today = str(date.today())
  return 'Dear ' + me + ', todays date is ' + today)
  
td = printNow('Alfrondso')
print (td)
```
## Classes

Python is an object oriented programming language. An object is a package with variables, functions and procedures that is only available through the object.

An object can inherit another object. Then it extends its set of variables, functions and procedures. If you have an object income say and inherit another object tax. Then you can use the income object to present both your total income and your tax and then calculate your available means.

The object is programmed in a class. an example of such a class is shown below.
```
class myClass:    
  def __init__(self):     
    self.name = "Alfrondso"
    self.age = 33	
  def getMyAge(self):
    return self.age	
  def printMyName(self, greeting):
    print (greeting, self.name)	
# Test the class
me = myClass()
me.printMyName('Hi! ')
print('Old man, you know you are ', me.getMyAge())
```
The line starting with def __init ... is the constructor. This code will be executed automatically when the class is initiated on your system.

You can now make a class that inherits myClass and see what we can do. First store the class above in a file myclass.py. Then we make a new class in a separate file, newclass.py. 

 from myclass import myClass
 class newClass(myClass):
   def __init__(self):
   super().__init__()    
   def setMyAge(self, yrs):
     self.age = yrs	
   def birthyear (self):
     year = datetime.date.today().year
     return (year - self.age)	 
 me = newClass()
 me.setMyAge(12)
 print ('I was born in ', me.birthyear())


Here the line super().__init__() executes the constructor of the inherited class. This is performed in the constructor of this class.

== Parameter from command ==

You may want to add parameters with your Python command. An example could be

 python3 makestr.py Put me together

To be able to do something with the paramters:

# Put
# me
# together

You need to bring them into the program. One way of doing this is shown below:

 if __name__ == "__main__":  # This is usually at the bottom of the script.
   if len(sys.argv) > 1:     # Check if there are any parameters
       mystr = ''
       for n in range (1, len(sys.argv)) # Get each parameter in turn
          mystr = mystr + sys.argv[n]    # and concatinate them
       print (mystr)                     # When done, print the string

== Installing modules ==

There are a vast amount of modules that can be plugged into a Python script. They are imported to the python script you have by the line

 import openpyxl

This will include the module openpyxl that enables you to read and write Excel files. First time you run this code on a new system, the module is lacking on the computer and it must be fetched from the internet. This is done with a command in the terminal window:

 pip3 install openpyxl

You need to do this once only for each module you need.

== Learning more ==

This is a large topic handled rather briefly here. You should be able to navigate in the code in the scripts provided. If you wish to learn more, there is an excellent free course at: '''https://www.w3schools.com/python/default.asp'''

== Back ==

'''[[Main_Page|Main Page]]'''