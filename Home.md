Welcome to the ****Javascript-new-key-equivalent**** wiki!

This function works as like as `new` key word in javascript.

* [new keyword javascript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/new)

Generally, In javascript there are **three things** will be happened when new key is used 

``ex: var obj = new Add();``

# Three things
* create brand new object
* call the function with passed arguments in the scope of created object
* return object into variable

So, for the above steps if we have a function then that will be the replacement for `new` keyword

    function newKeyword() {
        if (arguments.length) {
            var args = arguments;
            var functionName = arguments[arguments.length - 1];
            args = [].pop.call(arguments);
            var object = {}; // create brand new object
            functionName.apply(object, args); // call the function with passed arguments in the scope of object
            return object; // return object into variable
        } else { //do nothing }
    }


# Usage

Download and include `new-keyword-equivalent.js` file in your html code and use as shown below

`var obj = newKeyword(argumentsInto_functionName, functionName);`

Pass `functionName` to which we create the object as last argument to newKeyword function, all other arguments will be taken into the arguments of `functionName` function
