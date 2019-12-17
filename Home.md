ISAPython - 20191206 - UBS Group #2
===================================

**Cheatsheets**

https://ehmatthes.github.io/pcc/cheatsheets/README.html 

 
*Basics:* https://github.com/ehmatthes/pcc/releases/download/v1.0.0/beginners_python_cheat_sheet_pcc.pdf


**Task 1**

Implement a function that should take one parameter as input called the_list.

Function should return a new list that is based only on last 5 elements of input list.

Elements of new list should be squared values of original element, but only if original element contained digit '7'.

For example, for input list:

[1, 1, 3, 4, 7, 7, 2]

The return list should be:

[49, 49]

LEVEL UP: try to use as few lines of code as possible.

BONUS POINT: make it work for nested lists, e.g. 
[ [1,2], [3, 4, 55, 72], [4, 7, 22], [5, 87] ]


**Task 2**

Create a class called Zoo. It should store a count of animals per species/kind, e.g. ammount of lions, crocodiles, etc.

You should be able to create the class by passing the ammounts as keyword parameters.

Create method 'update', that takes keyword parameters and adjust the count for each keyword.


Example creation: 

z = Zoo(lion=3, panther=2)

Example update: 

z.update(lion=-1, cheetah=2)

Example initial count: 

initial_count = {'lion' : 2, 'tiger' : 4, 'parrot': 11, 'giraffe' : 2}


SOLUTION:
```
class Zoo(object):
    def __init__(self, **kwargs):
        print(kwargs)
        self.count = kwargs
        print(self.count)
        
    def update(self, **kwargs):
        for k in kwargs:
#             self.count[k] = self.count.get(k, 0) + kwargs[k]
            self.count[k] = max(0, self.count.get(k, 0) + kwargs[k])
```
