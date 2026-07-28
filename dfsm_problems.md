# Deterministic Finite State Machine Problems 

## Use

### Preparation

#### Problem 

Consider these five terms: *alphabet*, *states*, *start state*, *accepting state*, *rules*. For each definition provided below, match it with the term from the above list that is most aligned with the definition.

  * The first state of the machine when no input symbols have been read
  * Specifies set of possible input symbols
  * Specifies transitions between states as input symbols are read

#### Problem 

Given the finite state machine shown below, which of these three descriptions best describes the finite state machine? Choose the one best answer. 

  * This machine does NOT violate the constraint of *for each state, at most one transition on a given input symbol*
  * This machine does violate the constraint of *for each state, at most one transition on a given input symbol*, and state `q0` is where the violation occurs
  * This machine does violate the constraint of *for each state, at most one transition on a given input symbol*, and state `q1` is where the violation occurs
  
![](images\fsm\module1_preparationQuiz_q3.jpg)

#### Problem 

True or False: Given the finite state machine shown below, the trace that results from inputting the word $101$ into the machine will be `q0`,`q1`,`q1`,`q0`.

![](images\fsm\fsm.jpg)


### Warmup

#### Problem

Consider the alphabet (set of symbols) $\{a, b\}$.  How many total one-letter and two-letter words can be generated from that alphabet?

#### Setup

Consider the finite state machine below in answering the following questions. You can assume that the alphabet for this machine is the set of symbols $\{a, b\}$. 

Note that `a, b` on an arrow does **not** mean *an `a` symbol followed by a `b` symbol*; instead, it means *an `a` symbol or, independently, a `b` symbol*.  It would be written as two separate transitions if written out in text:

- `so:a>s1`
- `s0:b>s1`

The machine allows checking for the following structural pattern: *For words made up of the symbols `a` and `b`, the second symbol in the word is a `b` symbol*.

![A finite state machine that, for the alphabet {$a$,$b$}, represents the language of strings with a `b` symbol as the second symbol.](images/fsm/bAsSecondSymbol.jpg){#fig-bSecond}

##### Problem

How many states are there in the machine?

##### Problem

*True* or *False*: There is more than one accepting state in the machine.

##### Problem

Which of the following is not a transition encoded by the machine? *Choose all that apply.*

- `s0:a>s1`
- `s1:a>s1`
- `s1:b>s2`
- `s2:a>s2`
- `s2:b>s2`

##### Problem

How many transitions are there in the diagram of the machine?

##### Problem

How many of these four words are accepted by the machine: `b`, `ab`, `bab`, `bba`?

##### Problem

The trace `s0, s1, s3, s3` is a trace of which of the following words? *Choose all that apply* (more than one word could have the same trace).

- `a`
- `ab`
- `abb`
- `baa`
- `bbb`

##### Problem

*True* or *False*: All words *rejected* (not accepted) by this machine end in state `s3` when traced.

##### Problem

Which, if any, states in the machine are *not on a path to an accepting state* and could be removed from the drawing?

### Advanced


### Assess Yourself

#### Problem

Consider the finite state machine shown in the image associated with this question. The associated alphabet is {$a$,$b$}, the machine is fully described (all transitions and states are shown), and it obeys the constraint of "for a given state, at most one transition on a given symbol". How many transitions are in the machine (how many *rules* are encoded)? 

![](images/ay/ay1/DFSM_1.jpg)

*Choose the one best answer.*

* 1
* 2
* 3
* 4
* 5
* 6
* 7
* 8
* None of the above

#### Problem

For the same finite state machine, which of the following is/are NOT transitions in the machine? Check all that apply.

![](images/ay/ay1/DFSM_1.jpg)

*Choose all that apply.*

* q1:a>q3
* q2:b>q1
* q2:a>q1
* q3:b>q3
* q3:a>q4


#### Problem

For this finite state machine, which of the following is/are the accepting states?  You can assume the alphabet is {$a$,$b$}.

![](images/ay/ay1/DFSM_2.jpg)

*Choose all that apply.*

* q0
* q1
* q2
* q3
* None of the above


#### Problem

For the same finite state machine, the representation makes use of implicit transitions, not explicitly drawing the trash state or moves to the trash state. How many transitions are NOT present in the drawn image? You can assume that the alphabet is {$a$,$b$} and that it obeys the constraint of "for a given state, at most one transition on a given symbol".  

![](images/ay/ay1/DFSM_2.jpg)

*Choose the one best answer.*

* 1
* 2
* 4
* 6
* None of the above

#### Problem

Given the same finite state machine, which of the following words are accepted? 

![](images/ay/ay1/DFSM_2.jpg)

*Choose all that apply.*

* a
* b
* aa
* aaa
* aba
* aaaa
* abab
* the empty string (with no symbols)


#### Problem

Consider the finite state machine shown in the image associated with this question. Which of the following words are REJECTED?  Note that the machine is not explicitly drawing the trash state and moves to the trash state. You can assume the alphabet is {$0$,$1$} and that it obeys the constraint of "for a given state, at most one transition on a given symbol". Note I am asking about REJECTED words for this machine.

![](images/ay/ay1/DFSM_3.jpg)

*Choose all that apply.*

* 0
* 1
* 01
* 10
* 010
* 011
* 101
* 111

#### Problem

Given the same finite state machine, which of these accurately represents the trace of the accepted word $100$?

![](images/ay/ay1/DFSM_3.jpg)

*Choose the one best answer.*

* q0,q1
* q0,q1,q2
* q0,q1,q2,q2
* q0,q3,q4,q4
* q0,q1,q3,q4,q4
* q3,q4
