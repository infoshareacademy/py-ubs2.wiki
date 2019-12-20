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


**TASK 3**

Implement `log` decorator function that will print out into console (standard out) information that includes:
1. what is the name of called function/method?
2. what are positional attributes passed to function/method?
3. what are keyword attributes passed to function/method?


Example code of decorator with example usage. Observer when exception is raised if user is not admin. This means that decorator `check_is_admin` was called.
```
def check_is_admin(f):
    def wrapper(*args, **kwargs):
        if kwargs['username'] != 'admin':
            raise Exception("User not allowed.")
        return f(*args, **kwargs)    
        
    return wrapper

class Store(object):
    
    @check_is_admin
    def get_food(self, username, food):
        return {}
    
    @check_is_admin
    def put_food(self, username, food):
        return


# Everything is fine. User is admin. No exeception will be raised.
Store().get_food(username="admin", food=[])
# Line below will raise exception
Store().get_food(username="normaluser", food=[])
```


**TASK 4**

Sort list of cars by the ratio of max_speed to weight of car.

```
cars = [Car(202, 2250), Car(190, 2200), Car(180, 2100), Car(160, 1100)]
```


```
class Car(object):
    def __init__(self, max_speed, weight):
        self.max_speed = max_speed
        self.weight = weight
    
    def __repr__(self):
        return f"Car(max_speed={self.max_speed}, weight={self.weight})"
```

**TASK 5**

Create a function that takes in a list of names (strings) and creates a dictionary where:

1. keys a are lengths of the names
2. values are list of all names that have the same length

Example. For following names list:
```
['John', 'Johnny', 'Kate', 'Chris', 'Mike', 'Anna', 'Jon', 'Lex']
```
the following dictionary should be returned:
```
{ 3 : ['Jon',  'Lex'], 4 : ['John', 'Kate', Mike', 'Anna'], 5 : ['Chris'], 6 : ['Johnny']}
```
BONUS: what is a simpler way to implement it?


**TASK 6**

Create a class called utils that has 3 methods:

1. Method 'contains_zero' which takes list as input, and return True if there is a value in the list that is considered zero.

2. Method 'first_letters_up' which takes list of strings as input, and return a list of the same strings, but with first letter of each word in upper-case, e.g.

Input:
['anna kalinowska', 'robert rachwal']

Result:
['Anna Kalinowska', 'Rober Rachwal']

3. Method 'name_the_tuple' which takes two parameters: a tuple as first and a list of strings as second. It should return named tuple object with content of tuple and fields sames from string list.

Example namedtuple definition and usage:
```
Person = namedtuple('Person', ['name', 'age', 'gender'])
p = Person("John", 33, "male")
```


**TASK 7**

Create a function to find unique values in dictionary.

For input:

```
{1: "a", 2: "b", 3:"a"}
```

The result output should be:

```
["a", "b"]
```

**TASK 8**

Implement function has_invalid_fields that take list of strings as input. It should return True if there are parameters other than:

```
['name', 'id', 'age']
```

Return False otherwise. Which will mean that there are only above mentioned strings on the list.


Example input:
```
['name', 'name', 'id', 'age', 'name', 'id', 'dummy']
```

Result:
True

Example sets use:

```
A = {'a', 'b'}
B = {'a', 'b', 'c'}
C = B - A
print(C)
# Output:
# {'c'}
```

**TASK 9**

Get rid of all whitespace characters (spaces, tabs, newlines, etc.) in a file to reveal a message. Print it out as one line.

File to download (use 'Save Page As...' in Browser 'File' menu):
https://raw.githubusercontent.com/infoshareacademy/py-ubs1/master/labs/files/msg.txt


```
with open('files/base.txt') as file_object:
    lines = file_object.readlines()
    print(lines)
    
    new_lines = [l for l in lines]
    print(new_lines)
    
    print("\n".join(new_lines))
    
#     for L in file_object:
#         print(L.strip())
        
#    s = file_object.read()
#    print(s.split("\n"))

```



**TASK 10**

List for counters for words present in the file. What are the 10 most popular words?


File to process:
https://raw.githubusercontent.com/infoshareacademy/py-ubs1/master/labs/files/pg28198.txt

```
print(msg)
print(msg.replace("!!", "."))
print(msg.replace("!", ""))
import string
print((msg+"     .").strip(string.whitespace + ".!"))
```


**TASK 13**

Based on the same file as in the previous task:
File to process:
https://raw.githubusercontent.com/infoshareacademy/py-ubs1/master/labs/files/pg28198.txt


Get some additional info:
1. What's the number of unique words?
2. What's the most popular word that ends a sentence?
3. What's the longest sentence in text?
4. What's the most popular pair of words?

```
# Using translation table
line = "Hello! bunny@storez.com That's really $$$ and ####"
trans_table = dict.fromkeys(map(ord, string.punctuation), None)
line = line.translate(trans_table)
```

```
# Using regular expressions
import re

line = "Hello! bunny@storez.com That's really $$$ and ####"
line = re.sub('[!@#$]', '', line)
```


```
# SOLUTION
from collections import defaultdict
from operator import itemgetter
with open("files/pg28198.txt") as f:
    lines = f.readlines()
    d = defaultdict(int)
    for line in lines:
        for c in "".join((string.punctuation,
                          string.digits,
                          '\ufeff')):
            line = line.replace(c, "")
            
    
        for word in line.split():
            word = word.strip().lower()
            d[word] += 1
    print(sorted(list(d.items()),
                 reverse=True,
                 key=itemgetter(1))[:10])           
```

```
from collections import defaultdict
from operator import itemgetter
trans_table = dict.fromkeys(map(ord, string.punctuation+string.digits), None)
with open("files/pg28198.txt") as f:
    lines = f.read()[2614:]
    
    sentences = re.split('[\!\?\.]', lines)
    
    d = defaultdict(int)
    for sentence in sentences:
        print(sentence)
        sentence = sentence.translate(trans_table).strip()
        if sentence:
            word = sentence.split()[-1]
            d[word] += 1
    
    print(sorted(list(d.items()), key=itemgetter(1), reverse=True))
```

Regular expressions playground: https://pythex.org/

**TASK 14**

Covert file 'the_list.txt' into CSV format and save as new file (e.g.'the_list.csv'). Figure out what is the number of columns and how are they named.

File:
https://raw.githubusercontent.com/infoshareacademy/py-ubs1/master/labs/files/the_list.txt



**TASK 15**

```
# Configuration to show all the columns in console output
pd.set_option('display.max_columns', None)
pd.set_option('display.width', None)
```

CSV File: https://github.com/infoshareacademy/py-ubs1/blob/master/labs/files/the_list.csv

0. Read CSV file you've created in previous task.
1. Add column 'magic' to DataFrame with random numbers from normal distribution.
2. Add '4' to every 'Score' and multiply it by 5. The result should be stored in the same column. Use transformation here.
3. Create column 'percent' and insert 'Score' column value there, divided by 100.
4. What's the average 'Score' in 'Group 4'?


BONUS: 
1. Add additional column called 'AltGroup' with random values for each row. The values should be strings from the following list:

```
Runners
Cooks
Hikers
```

2. Get average, min and max values of 'Score' and 'Magic Score' columns for each combination of 'Group Name' and 'AltGroup' column.

Example result for one combination:
```
                      Score        Magic Score
Group 3    Cooks      8.000000     9.525938
```

3. (BONUS) Change values in column 'Group Name' from 

```
Group 1, Group 2, ...
```
to
```
G.01, G.02, ...
```
```
# Formatting example:
s = f"files/chaos/{year}/{month:02d}"
```


**TASK 16**

```
# Creating directory:
import pathlib
pathlib.Path('files/chaos/2019/01').mkdir(parents=True, exist_ok=True)
```
Create a script to generate multiple CSV files in a nested directories structure.

Each CSV file should be create as follows:

1. Have 86400 rows.
2. Have 4 column filled with random values:
```
 'p': random values from 10 to 20 (uniform distribution)
 'dis': random values from normal distribution with mean value of 100
 'A': random integer from 10 to 1000
 'R': random choice from 3 values: 'Y', 'N', 'UNKNOWN'
```

Check numpy.random for helpful methods, like np.random.randint.

THE STRUCTURE of directories with CSV files should be as follows:
```
YEAR/MONTH/(year)(month)(id).csv
```
For example:
```
2018/03/201803004.csv
```
NOTE: 'month' and 'day' are formatted with leading zeroes. Meaning '02' for value '2', or '003' instead of '3'. See specification of values below.

You should create all possible CSV files for following values:
```
year: 2008-2010
month: 1-12
id: 1-52
```

```
# SOLUTION:
for year in range(2008, 2009):
    for month in range(1, 2):
        pathlib.Path(f"files/data/{year}/{month:02d}").mkdir(parents=True, exist_ok=True)
        for id in range(1, 11):
            df = pd.DataFrame(
                {'p' : np.random.uniform(10, 20, ROWS_N),
                 'dis' : np.random.normal(100, 1, ROWS_N),
                 'A' : np.random.randint(10, 1001, ROWS_N),
                 'R' : np.random.choice(['Y','N', 'UNKNOWN'], ROWS_N)})
            df.to_csv(f"files/data/{year}/{month:02d}/{year}{month:02d}{id:03d}.csv")
```


**TASK 17**

Create following new CSV file based on the CSV files created previously.

Each row in new CSV file corresponds to processing one CSV file.
New CSV should have following columns.

```
'year' : year from directory path in number format
'month' : month from directory in number format
'filename' : name of CSV file processed (e.g. '201803004.csv')
'p' : average value of all 'p' values in given CSV file
'dis' : average value of all 'dis' values in given CSV file
'A' : median value of all 'A' values in given CSV file
'R' : most common value from all 'R' values in given CSV file
```


**PROFILING**

```
conda install line_profiler
```

```
%load_ext line_profiler
```

```
def fc():
    for year in range(2008, 2009):
        for month in range(1, 2):
            pathlib.Path(f"files/data/{year}/{month:02d}").mkdir(parents=True, exist_ok=True)
            for id in range(1, 103):
                df = pd.DataFrame(
                    {'p' : np.random.uniform(10, 20, ROWS_N),
                     'dis' : np.random.normal(100, 1, ROWS_N),
                     'A' : np.random.randint(10, 1001, ROWS_N),
                     'R' : np.random.choice(['Y','N', 'UNKNOWN'], ROWS_N)})
                df.to_csv(f"files/data/{year}/{month:02d}/{year}{month:02d}{id:03d}.csv")
```

```
%lprun -f sc sc()
```

**SURVEY**
https://ankiety.is-academy.pl/poll/-LDjsR30ylyU72y0gH8E/-Lvuk7eAGHPF9NiPHhSr