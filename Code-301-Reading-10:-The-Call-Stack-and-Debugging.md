**What is the call stack?**  

The call stack is essentially the JavaScript interpreter's to do list. When your browser or Node.js interpreter looks at the code, it looks for the first function that is called and adds that to the to do list. If there is another function called inside that first function, it adds that inner function to the to do list, and if that inner function calls yet another function, that also gets added to the to do list and so on. Once the _inner_ inner function completes, it gets erased from the to do list (i.e. the last thing on the list is completed first). 

Helpful video with Colt Steele explaining the call stack while using a stack of books as a visual: [The JS Call Stack Explained In 9 Minutes](https://www.youtube.com/watch?v=W8AeMrVtFLY)

**Where can I see this in action?**  

Open your Chrome Dev Tools and go to the Sources tab. On the right-side panel there is a Call Stack section. You can put in a breakpoint and then step through your code to see functions being added and removed from the stack as they are completed.  

![image](https://user-images.githubusercontent.com/20711501/68484612-741d1d80-01f2-11ea-8968-1feb57302bde.png)

**How does understanding the call stack help in debugging?**  

Your error messages will show the stack list so that you can isolate the function that was causing an issue.  

![image](https://user-images.githubusercontent.com/20711501/68484517-433ce880-01f2-11ea-81d9-590881e114c9.png)



