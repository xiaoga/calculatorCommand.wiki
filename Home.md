# Environment

jdk 8，maven 3.6.3，idea 2020.2


# Releases

You can get the releases jar [calculator release](https://github.com/xiaoga/calculatorCommand/tree/master/release)

Once you download the jar , you can run command below to test the function

`
java -jar calculatorDemo-2.0-SNAPSHOT-jar-with-dependencies.jar
`

# other information

You can get Features  [here](https://github.com/xiaoga/calculatorCommand/wiki/Features)

You can get some information about test [here](https://github.com/xiaoga/calculatorCommand/wiki/About-test)



# system components introduction

about the component diagram and class diagram please download [here in image folder](https://github.com/xiaoga/calculatorCommand/tree/master/DocumentAndImage)

the component diagram describe the high level component and their dependencies.

the class diagram describe the detail relationship among the classes. 

if you cannot see the picture here , you can clone the project and download the picture to local and check that.

![component](https://github.com/xiaoga/calculatorCommand/blob/master/DocumentAndImage/component.jpg)

there are there major components in this system

1. container component

2. calculate component

3. command component

## 1. application IOC container

it is a very simple container , include ApplicationContext and RegisterBeanEnum.

### how does it work

RegisterBeanEnum: 

you need to register all the service which you need into this Enum, so system can automatically load beans when start.

ApplicationContext: 

there is a context inside this class. all the instance will be saved there. 

there is an init method. when it is called, system will automatically start container and init bean.



### todo

if have time i will add annotation to mark which classes need to be create and which bean need to be reference injected that will give developer better experience, and the experience will super close to spring.

## 2. calculate component

it is the entrance of calculator engine. there are only a few logic inside.
i use template pattern to do this part , define flow in abstract class and implement in detail class. it will be possible for us to add some other way to implement this flow via change template or add new detail class.
 
### how does it work

CalculatorFacade:

it is the interface with one method "processCommand". to deal with the input string.

AbstractCalculatorFacade: 

this is the abstract class. it is a template. call abstract method follow the sequence below.

preProcess: do something before process

postProcess: do something after process

process: deal with major logic . 

CalculatorFacadeImpl:

this is the detail implement class which implements the method "process". in our case I split input and call command engine.


## 3. calculate command engine

it is the core function model in this system which deal with all the detail logic of the product.
i use command pattern to solve the problem. each method is a command , all the command should be registered in OperateCommandEnum. so if you want to add one more function just add a command and register .

### how does it work

OperateCommandEnum: all the input command and detail command class mapping are here. it will help system understand which command should be used when receive input.

commandExecutor: 

it is the interface of the command engine.

CommandExecutorImpl: 

it implements the interface dealing with the logic. it will identify whether the command belongs to the operation or input. if it is operation, it will use the right command to solve the problem. if it is just a input thing, that will be done by it.

CalculateCommand: 

that is the interface of command all the command will implement that.

AbstractCalculateCommand: 

there are some common functions located in this class.

Command*: 

these are the detail command which deal with the detail logic.

DataDao: 

interface of the data operation layer

DataDaoImpl: 

implement of data operation layer to deal with the function of data exchanging 

DataContext: 

data cache. all the numbers and operations will ba saved here.

there is a contextStack, which is used to save input and output.

there is a undoStack, which is used to save undo info so that "undo" can be done.


