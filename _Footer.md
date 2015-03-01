#The State Framework
Because the states of this inverter were beginning to become non-trivial, and because I wanted to gain a firsthand knowledge of implementing state frameworks in C, I decided to knit together my own API of sorts for constructing state machines. The outline of the this framework borrows heavily from OOP; thought it is a common belief that C is not an object oriented language, object oriented patterns in C can be implemented with a bit of wrangling. Although the implementation itself can be a bit obtuse, its use is quite simple. Grab a cup of coffee, and come with me if you want to implement fast state machines in C.

#Pointers to Functions
If you've dealt with C for any extended length of time, you've probably encountered pointers. Most programmers struggle with this concept, as it does not follow quite as logically as the syntax that you learn before it, so what I'm about to say may send you running: pointers to functions. I know, sounds scary - but bear with me. 

We use pointers to just about every other type in C; we can point to the first index of an array, to an integer, so why not a function? The major benefit of this implementation is two-fold. First, it is *fast*. Second, since our goal is an OOP style state-framework, this technique lends itself quite well to our final goal. 

So how is a pointer to a function declared? Like so:

```C
typedef void (*State)(Fsm *, Event const *);
```
The definition above used the C keyword `typedef`. What `typedef` allows us to do is to declare a new data type for our own use. In this case, our type is 'pointer to function.' This is an enabling tool for representing the state of a machine as a function.

The next step trick is to use structures to organize all of our data in a meaningful way - for our purposes, you can think of these structs as classes, save for the fact that their methods are declared outside of the structure itself. Allow me to make a structure for the FSM itself, and call it 'Fsm.' Here's how we do it:

```C
struct Fsm
{
        /*
           The function being pointed to, or the 'state'
         */
        State state__; /* the current state */
};
```

The Fsm struct stores the function pointer as its sole attribute. Note that I'm using the trailing underscores to indicate that the variable is private and should not be tampered with in a nod to the Python style of adding leading underscores to indicate such members of classes. I will probably switch to leading underscores in a later revision, but this is wholly unrelated to the current discussion.

Students of electrical and computer engineering should be familiar with the concept that state machines respond to what are formally known as 'input alphabets.' These alphabets have strict definitions from a mathematical standpoint, but for our purposes, all we need to understand is that the machine should transition according to a certain mapping if it gets an event, and should - typically - do nothing if we *do not* send it an event. Accordingly, we should also declare some structure to manage event signals. This is done with 

```C
struct Event
{
        Signal signal;
};
```

At this point we're ready to implement the functions that will manage this framework and allow for the creation of arbitrary state machines. These functions are inlined for speed - they eliminate a lot of the overhead of normal function calls - and they are well suited to this implementation since we are very concerned with speed and efficiency on our micros.

First up, we need to initialize the current state, i.e. give it something to point to, i.e. we will create an Fsm struct and invoke a function pointer for it to use. We will also set this pointer to the initial state of the FSM. We will do this with:
```C
#define _FsmCtor_(self_, init_) ((self_)->state__ = (State)(init_))
```
Don't worry if this is unclear yet - we are actually going to use this inlined function in a wrapper function implemented in our particular FSM. I think it will make more sense in the [Example]() below.

Next, we will probably want to go about triggering our initial transition. This is to say, our Fsm now points to the function we are using as the initialization state where we can do all the prep work we may need for the smooth operation of the Fsm, but now we want to get to work and make the machine run. We will trigger the initial transition with the following:
```C
#define FsmInit(self_, e_) (*(self_)->state__)((self_), (e_))
```


Now we've got a state machine that is in some state - the Fsm 'class' is pointing to some function we are using as a state - and we are ready to respond to events. How do we do it? With this inlined macro:

```C
#define FsmDispatch(self_, e_) (*(self_)->state__)((self_), (e_))
```
This will take some member of our particular Event structure that we defined above, and send the event to the function for it to respond to. This response is usually some action or state transition, or both. 

Finally, to round out our Fsm back-bone functions, we need something to actually implement the state transition, i.e. some function that updates the pointer and sets it to the new state when appropriate. This is accomplished with the following macro:

```C
#define _FsmTran_(self_, targ_) ((self_)->state__ = (State)(targ_))
```

I know this is a bit to follow, but stay with me. I think an example will clear things up a bit:

#Example
Let's implement a state machine for managing the control of an H-Bridge circuit. Without getting into the nitty-gritty of the hardware implementation, an H-Bridge circuit is capable of switching the polarity of its output given a fixed input, i.e. it can control the bi-directional flow of current through a circuit on the output end. This bridge circuit has myriad uses - for our purposes, we will be suing it to generate the signals needed to approximate a sinusoidal output.
####hBridgeFSM.h

```C

#ifndef H_BRIDGE_FSM_H
#define H_BRIDGE_FSM_H

/////////////////////////////////////////
//Declaration of FSM and Event objects //
/////////////////////////////////////////
 
typedef struct hBridge hBridge;
typedef struct hBridgeEvent hBridgeEvent;

//////////////////////////////////////////////////////////////////////////////
// hBridge FSM - Public Type Definitions for hBridge FSM and hBridge Events //
//////////////////////////////////////////////////////////////////////////////

/**
* @brief 'type naming' of the FSM object
*
* The 'hBridge' struct is a container for the FSM base class.
* Other attributes of the class are included. Class methods are
* implemented following these definitions.
*/
struct hBridge
{
    Fsm super_; /* extend the Fsm class */
    //Attributes
};

struct hBridgeEvent
{
    Event super_; /* extend the Event class */
    //Attributes
    char code;
};


////////////////////////////////////
// Declaration of state functions //
////////////////////////////////////

/**
* @brief Constructor Function
* This function is to be used for 'instantiating' state machines
* @code(.c)
*     hBridge hBridge;
*     hBridgeCtor(&hBridge);
* @endcode
* hBridgeCtor is a wrapper function for a call to:
* @code
*     _FsmCtor_(&self->super_, &hBridge_initial);
* @endcode
* which uses the 'super class'
*
* @param self self reference to hBridgeFSM
*/
void hBridgeCtor(hBridge *self);
/**
* @brief Entry state to be used for initialization and setup of the state machine.
* 
* Implements the initial transition of the hBridge FSM. To be used for initializations
* and setup of the machine. Can also serve no function but to transition to the default or
* zero states. 
*
* @param self self reference to hBridgeFSM
* @param e    event
*/
void hBridge_initial(hBridge *self, Event const *e);

/**
* Implements the default transition
* @param self self reference to hBridgeFSM
* @param e    event
*/
void hBridge_default(hBridge *self, Event const *e);

/**
* Implements the state handler for the case that the H-Bridge
* is supplying +Vdc to the input of the RLC filter.
*
* @param self self reference to hBridgeFSM
* @param e    event
*/
void hBridge_VDC(hBridge *self, Event const *e);

/**
* Implements the state handler for the case that the H-Bridge
* is supplying zero volts DC to the input of the RLC filter.
* @param self self reference to hBridgeFSM
* @param e    event
*/
void hBridge_Zero(hBridge *self, Event const *e);

/**
* Implements the state handler for the case that the H-Bridge
* is supplying -Vdc to the input of the RLC filter.
* @param self self reference to hBridgeFSM
* @param e    event
*/
void hBridge_negVDC(hBridge *self, Event const *e);

/**
 * Implements the transition logic for a particular state machine. Uses a switch to 
 * respond to various inputs depending on the current state of the machine.
 * 
 * @param self self reference to hBridgeFSM
 * @param e    event
 */
void hBridgeTransitionFunction(hBridge self, hBridge *e)

#endif
```
A couple things to note: for the most part, we are not going to use the inlined functions directly, but rather build wrappers for them in our particular state machine implementations. In the hBridge example above, we've declared wrappers for the constructor, initialization, transition, and have declared functions that will serve as our states. I should note that the 'transition function' monicker is a bit of a misnomer, as it merely determines the correct signal to send to the function. The functions themselves respond to these signals and call the inlined transition functions.

Let's take a look under the hood:

####hBridgeFSM.c
```C
#include "fsm.h"
#include "hBridgeFSM.h"
#include <stdio.h>
#include <ctype.h>

/****************************************************************
Events
****************************************************************/
/* signals used by the hBridge FSM */
enum
{
    NEG_VDC,    //q = -1
    ZERO_VDC,   //q = 0
    VDC,        //q = 1
    NO_EVENT,   //qDot = 0
};

/**
* Begin State Defintiions
*/

void hBridgeCtor(hBridge *self)
{
    _FsmCtor_(&self->super_, &hBridge_initial);
}

void hBridge_initial(hBridge *self, Event const *e)
{
    /* ... initialization of hBridge attributes */
    printf("hBridge initialized");
    _FsmTran_((Fsm *)self, &hBridge_default);
}

void hBridge_default(hBridge *self, Event const *e)
{
    switch (e->signal)
    {

        case NEG_VDC:
            printf("H-bridge to negVDC");
            _FsmTran_((Fsm *)self, &hBridge_negVDC);
            break;

        case ZERO_VDC:
            printf("H-bridge to zero");
            _FsmTran_((Fsm *)self, &hBridge_Zero);
            break;

        case VDC:
            printf("H-bridge to VDC");
            _FsmTran_((Fsm *)self, &hBridge_VDC);
            break;

        case NO_EVENT:
            printf("defaultNOEVENT");
            _FsmTran_((Fsm *)self, &hBridge_Zero);
            break;
    }
}


void hBridge_VDC(hBridge *self, Event const *e)
{
    switch (e->signal)
    {
        case NEG_VDC:
            printf("H-bridge to negVDC");
            _FsmTran_((Fsm *)self, &hBridge_negVDC);
            break;

        case ZERO_VDC:
            printf("H-bridge to zero");
            _FsmTran_((Fsm *)self, &hBridge_Zero);
            break;

        default:
            printf("hBridge_VDC");
            _FsmTran_((Fsm *)self, &hBridge_VDC);
            break;
    }
}

void hBridge_Zero(hBridge *self, Event const *e)
{
    switch (e->signal)
    {
        case VDC:
            printf("H-bridge to VDC");
            _FsmTran_((Fsm *)self, &hBridge_VDC);
            break;

        case NEG_VDC:
            printf("H-bridge to negVDC");
            _FsmTran_((Fsm *)self, &hBridge_negVDC);
            break;

        default:
            printf("hBridge_Zero");
            _FsmTran_((Fsm *)self, &hBridge_Zero);
            break;

    }
}

void hBridge_negVDC(hBridge *self, Event const *e)
{
    switch (e->signal)
    {
        case VDC:
            printf("H-bridge to VDC");
            _FsmTran_((Fsm *)self, &hBridge_VDC);
            break;

        case ZERO_VDC:
            printf("H-bridge to zero");
            _FsmTran_((Fsm *)self, &hBridge_Zero);
            break;

        default:
            printf("hBridge_negVDC");
            _FsmTran_((Fsm *)self, &hBridge_negVDC);
            break;
    }
}
/**
* End State Definitions
*/

/**
* @brief Used to determine the event that should be passed to the FsmDispatch function
*
* Using the hBridgeEvent class, we utilize the data variable 'code' to switch the signal
* of the Event super-class. Next, we take the updated Event signal and dispatch it to
* the current state function pointed to by Fsm of the class hBridge.
*
*
* @param self [description]
* @param e    [description]
*/

char hBridgeTransitionFunction(hBridge self, hBridgeEvent *e)
{
    //After dereferencing, self is an hBridge object
    //
    //hBridgeEvent e is a wrapper structure containing members Char code, and Event super_.
    //  Code is just a data variable used to switch the signal attribute of the super_ Event.
    //  In our case, code should be a tuple of Il and Vc, used to switch the signal of the Event structure.
    //  The super_ Event is then passed to the dispatch function which calls the state function.
    //  The state function reads the signal and responds with the appropriate transition.

    //First, get the event pointed to by hBridge event
    //Next, get the signal pointed to by the event in hBridgeEvent

    void    *funptr = self.super_.state__;
    //void    *funptr = self->super_.state__;

    if(funptr == &hBridge_default){
        switch (e->code)                  //This switch uses the data attribute 'code' of the hBridge Event
        {
            case '.' : return -1;          // terminate the test
            case '+' : e->super_.signal = VDC; break;
            case '-' : e->super_.signal = NEG_VDC; break;
            case '0' : e->super_.signal = ZERO_VDC; break;

            default : e->super_.signal = NO_EVENT; break;
        }
    }
    else if(funptr == &hBridge_VDC){
        switch (e->code)                  //This switch uses the data attribute 'code' of the hBridge Event
        {
            case '.' : return -1;          // terminate the test
            case '+' : e->super_.signal = VDC; break;
            case '-' : e->super_.signal = NEG_VDC; break;
            case '0' : e->super_.signal = ZERO_VDC; break;

            default : e->super_.signal = NO_EVENT; break;
        }
    }
    else if(funptr == &hBridge_Zero){
        switch (e->code)                  //This switch uses the data attribute 'code' of the hBridge Event
        {
            case '.' : return -1;          // terminate the test
            case '+' : e->super_.signal = VDC; break;
            case '-' : e->super_.signal = NEG_VDC; break;
            case '0' : e->super_.signal = ZERO_VDC; break;

            default : e->super_.signal = NO_EVENT; break;
        }
    }
    else if(funptr == &hBridge_negVDC){
        switch (e->code)                  //This switch uses the data attribute 'code' of the hBridge Event
        {
            case '.' : return -1;          // terminate the test
            case '+' : e->super_.signal = VDC; break;
            case '-' : e->super_.signal = NEG_VDC; break;
            case '0' : e->super_.signal = ZERO_VDC; break;

            default : e->super_.signal = NO_EVENT; break;
        }
    }
    else
        ;

    return 0;
}
```

First things first, I've included the Fsm header file which contains all of the nice inlined functions and the 'super-classes' we have used to build our particular Fsm classes for this machine. I've also included the particular header for our implementation which has all the wrapper functions, defines our inherited classes, and provides the function prototypes which make up our states.

After this, we set out to implement all of the function prototypes. These all follow a nearly identical pattern where only the particulars of events and transitions change. Take the hBridge_zero function, for example. It has a `switch` with cases corresponding to all the events that this particular state should care about. In these initial development stages, I've found it useful to run this code in an IDE for debugging purposes, hence the `printf` statements. If the state gets an event to, say, switch Vdc - positive output - then the code for that case executes, and we call the inlined transition function and give it the address of the function we want to go to next. To work with keyboard input, I've built my transition function to generate event signals from certain keys. Here '+' switches us to positive output, '-' switches to negative output and '0' switches to zero output. 

For implementation on a micro, I could have these signals be generated in response to the values being read at the ADC, for example. 

Tha `main.c` for this would look something like the following:
####main.c
```C
#include "fsm.h"
#include "inverterFSM.h"
#include <stdio.h>
#include <ctype.h>
#include <execinfo.h>

int main()
{
    int returner = 0;
    //Declare the variable k to be of the type 'hBridge', where hBridge is the class
    //wrapping the FSM
    hBridge k;

    //Take the class hBridge, get the FSM it contains, and point it to an initialization state
    hBridgeCtor(&k);
    FsmInit((Fsm *)&k, 0);
    for (;;)
    {
        hBridgeEvent ke;                   //make a new event on every cycle
        printf("\nSignal<-");             //output the signal attribute of the event object

        //ke.code should be the value sampled at ADC for actual implementation
        ke.code = getc(stdin);            //obtain user input, use the data attribute 'code' to store it
        getc(stdin);                      //discard newline '\n' //

        void    *funptr = k.super_.state__;
        backtrace_symbols_fd(&funptr, 1, 1);

        returner = hBridgeTransitionFunction(k, &ke);
        if(returner == -1) return 0;
        FsmDispatch((Fsm *)&k, (Event *)&ke);  //dispatch

        funptr = k.super_.state__;
        backtrace_symbols_fd(&funptr, 1, 1);
    }
    return 0;
}

```

In the above code, we tie it all together. First, I declare a variable `k` to be of the type hBridge. This is done in a bit of a nuanced way using C's capability to `typedef`. I will not delve into this topic at this time. From here, we call the hBridge constructor that we prototyped and defined in the preceding header in implementation files. After the Fsm object is pointing to the initial state, we trigger the initial transition which really sets the machine in motion. 

On every cycle, I create a new event which I will populate with keyboard input for the sake of running this on a desktop computer for testing. Note the use of `void *funptr = k.super_.state__;` and `backtrace_symbols_fd(&funptr, 1, 1);`. These are for debugging purposes so we can get some nice feedback from our machine. This allows us to print out the name of the function being pointed to at any given time. I call this before and after the event signals are dispatched to illustrate the transitions. 

Keyboard input given, following the signals prescribed in the transition function, will cause this machine to change states. 

This has been a brief intro to making state machines in C using OO techniques.