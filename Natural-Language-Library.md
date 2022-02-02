
# Natural Language Library

Welcome to the NLL wiki!

Natural language Library ହେଉଛି ଏକ Python ଲାଇବ୍ରେରୀ ଯାହା ଲୋକଙ୍କୁ ମାତୃଭାଷାରେ ପାଇଥନ୍ ସହିତ କୋଡ୍ କରିବାରେ ସାହାଯ୍ୟ କରେ | ସାଧାରଣ ଲୋକଙ୍କ ଉନ୍ନତି ପାଇଁ ଏହି ପ୍ରକଳ୍ପର ମୂଳ ଲକ୍ଷ୍ୟ | ଆମର ଲକ୍ଷ୍ୟ ହେଉଛି ଆଞ୍ଚଳିକ ଭାଷାରେ ଏକ ପାଇଥନ୍ ଲାଇବ୍ରେରୀ ସୃଷ୍ଟି କରିବା | ବିଭିନ୍ନ ସ୍ଥାନ ଏବଂ ବିଭିନ୍ନ ଭାଷାର ଲୋକମାନେ ପାଇଥନ୍ ପ୍ରୋଗ୍ରାମିଂ ଶିଖିବାରେ ସକ୍ଷମ ହେବେ ଏବଂ ସେମାନଙ୍କର ମାତୃଭାଷାରେ ସେମାନଙ୍କର କାର୍ଯ୍ୟ କରିପାରିବେ |


## HelloWorld.py

	ମୁଦ୍ରଣ("ନମସ୍କାର ବିଶ୍ୱବାସି")

## ଶୀଘ୍ର ଆରମ୍ଭ ପାଇଁ 

	wget 
	import 
	



	

## ମୁଖ୍ୟ ଶବ୍ଦଗୁଡ଼ିକର ସଂକ୍ଷିପ୍ତ ସମୀକ୍ଷା |

ଅଧିକ ବିବରଣୀ ପାଇଁ [wiki](https://github.com/TestGit642/NaturalLanguageLibrary/wiki) ଯାଞ୍ଚ କରନ୍ତୁ |

False `ମିଥ୍ୟା`

True `ସତ୍ୟ`

Input `ନିବେଶ`

Addition `ମିଶାଣ`

Substraction `ବିଯୁକ୍ତ`

Multiplication `ଗୁଣନ`

Division `ହରଣ`

Modulus  `ମାପାଙ୍କ`

Print `ମୁଦ୍ରଣ`

Help `ସାହାଯ୍ୟ`

IP Address `କମ୍ପ୍ୟୁଟର_ଠିକଣ`

System Name `କମ୍ପ୍ୟୁଟର_ନାମ`

Network Info `ନେଟୱର୍କ_ତଥ୍ୟ`

Current Directory `କେଉଁଜାଗା`

Processor Name `ସଞ୍ଚାଳକ`

Architechture `ସଞ୍ଚାଳକସଂସ୍କରଣ`

OS Details `ପରିଚାଳନାନାମସଂସ୍କରଣ`

Directory Details `କଣଅଛି`

File Size `ଓଜନ`




## Main method
A Python program doesn't required a main method. The form is just simple:
```
କମ୍ପ୍ୟୁଟର_ନାମ()
[Function]

ତୁମର କମ୍ପ୍ୟୁଟର ନାମ ହେଉଛି: DESKTOP-MRVFB7Q
[Output]

```
The simplest possible Python program that print something


```
ମୁଦ୍ରଣ("ନମସ୍କାର ବିଶ୍ୱବାସି")
```

## Statements

### Printing
The statement `ମୁଦ୍ରଣ` is used to print strings or variables.
Printing a string
```
ମୁଦ୍ରଣ "ଜୟ ସାଇରାମ |"
```
Printing a variable
```
ମୁଦ୍ରଣ myvar
```
### Input
The statement `ନିବେଶ` is used to take input from user.

### Declaring variables
Python supports Unicode. You can give any name to your variable, but it must not started with a number or any special characters. A value must be given to the variable when it is declared.
```
ପ୍ରଥମନାମ = ରାମ

ବୟସ = 15
```
#### Arithmetic operations
Plus
```
ଯୋଗ(),ମିଶାଣ()
```
Minus
```
ବିଯୁକ୍ତ()
```
Multiplication
```
ଗୁଣନ()
```
Division
```
ହରଣ()
```

All the arithmetic operations have the same precedence.

**Example** `ହରଣ(40,2)`

```
a=25
b=25
ମିଶାଣ(a,b)
```

## Sorting



Bubble sort
```
କ୍ରମ()
```
Merge sort
```
ଭାଗମିଶାଅକ୍ରମ()
```
Insertion sort
```
ବଡକ୍ରମ()
```
Selection sort
```
ଚୟନକ୍ରମ()
```

**Example** `ଭାଗମିଶାଅକ୍ରମ`
```
def ଭାଗମିଶାଅକ୍ରମ(unsorted_list):
   if len(unsorted_list) <= 1:
      return unsorted_list
# Find the middle point and devide it
   middle = len(unsorted_list) // 2
   left_list = unsorted_list[:middle]
   right_list = unsorted_list[middle:]

   left_list = ଭାଗମିଶାଅକ୍ରମ(left_list)
   right_list = ଭାଗମିଶାଅକ୍ରମ(right_list)
   return list(merge(left_list, right_list))
```

### Searching
These are different searching techniques that are being used .

Linear search
```
ଖୋଜିବା()
```
Binary search
```
ଶୀଘ୍ରଖୋଜିବା()
```
Jump search
```
ଅତିକ୍ରମକରିଖୋଜିବା()
```
Interpolation Search
```
ପ୍ରକ୍ଷେପ()
```
Fibonacci Search
```
ଫିବୋନାକ୍ସିସନ୍ଧାନ()
```

**Example** `ଖୋଜିବା`
```
def  ଖୋଜିବା(lys, element):
    for i in range (len(lys)):
        if lys[i] == element:
            return i
    return -1
```

## Platform and OS Module

For Help!
```
ସାହାଯ୍ୟ()
```
For File Size
```
ଓଜନ(ଫାଇଲ୍ ନାମ)
```
Files in folder
```
କଣଅଛି(ଫୋଲ୍ଡର ନାମ)
```
For Network Info
```
ମୁଦ୍ରଣ(ନେଟୱର୍କ_ତଥ୍ୟ)
```
For System Name
```
କମ୍ପ୍ୟୁଟର_ନାମ()
```
For IP address
```
କମ୍ପ୍ୟୁଟର_ଠିକଣା()
```
For Processor Name
```
ମୁଦ୍ରଣ(ସଞ୍ଚାଳକ)
```
For Platform Info
```
ମୁଦ୍ରଣ(ପରିଚାଳନାନାମସଂସ୍କରଣ)
```
## Feature examples
କମ୍ପ୍ୟୁଟର_ନାମ()


କମ୍ପ୍ୟୁଟର_ଠିକଣା()

```
ତୁମର କମ୍ପ୍ୟୁଟର ନାମ ହେଉଛି: DESKTOP-MRVFB7Q
ତୁମର କମ୍ପ୍ୟୁଟର ଠିକଣା ହେଉଛି: 172.108.101.51

```


### Print all the Network Information Regarding System that is being used
Input
```
ମୁଦ୍ରଣ ("ନେଟୱର୍କ_ତଥ୍ୟ")
```
Output
```
