# environment
jdk 8，maven 3.6.3，idea 2020.2

# product features
## about the function
you can input the number and operator in console , system will calculate and display the result.

## detail features
so far it support +, -, *, /, sqrt, clear, undo
+: 1+1 =2
-: 2-1 =1
*: 2*3 =6
/: 6/2 =3
sqrt: 4 sqrt=2
clear: clear all the element you input. i.e. if you input 1,2,3,4,5,clear the result will be ""(empty)
undo: will undo the last operate. i.e. if you do 2 3 *,result will be 6. if you undo right after that, result will be 2 3.

# system components
there are there major components in this system
1. application IOC container
2. calculater facade
3. command funcion

## 1. application IOC container
### how does it work
it is a very simple container , include ApplicationContext and RegisterBeanEnum.

RegisterBeanEnum: 
you need to register all the service which you need into this Enum, so system can automatically load beans when start.

ApplicationContext: 
there is a context inside this class. all the instance will be saved there. 
there is an init method. when it is called, system will automatically start container and init bean.
there is a contextStack, which is used to save input and output.
there is a undoStack, which is used to save undo info so that "undo" can be done.

### todo
if have time i will add annotation to mark which classes need to be create and which bean need to be reference injected that will give developer better experience, and the experience will super close to spring.

## 2. calculater facade
it is the entrance of calculator engine.
i use template pattern to do this part , define flow in abstract class and implement in detail class. it will be possible for us to add some other way to implement this flow via change template or add new detail class.
 
AbstractCalculatorFacade: 
preProcess: do something before process
postProcess: do something after process
process: deal with major logic . in our case i just call command engine.