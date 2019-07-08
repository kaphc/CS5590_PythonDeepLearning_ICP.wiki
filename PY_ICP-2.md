## ICP-2
1. Weight conversion
2. Print alternative characters
3. File operation
## 1. Weight conversion
1.1 We got a number of students using input() function.<br>
1.2 Used for loop to get the students weight from the range 0 to the total number of students.<br>
1.3 and we have also multiplied each of these weight by 0.453592 and appended it to a list.<br>
```
strength = int(input("Enter the number of students : "))

weightLBS = []
weightKGS = []

for student in range(strength):
    weight = float(input("Enter the " + str(student) + " student weight in LBS : "))
    weightLBS.append(weight)
    weight = weight * 0.453592
    weightKGS.append(round(weight, 2))

print("Students weight in LBS")
print(weightLBS)
print("Students weight in KGS")
print(weightKGS)
```
## 2. Print alternative characters
Used [::2] to get alternative characters from the string.
```
def string_alternative(message):
    return message[::2]


if __name__ == '__main__':
    message = input("Enter a message : ")
    alternative_message = string_alternative(message)
    print("Alternative characters in message : " + alternative_message)
```
## 3. File operation
3.1 Read the document file using open("document name", "mode of file access").<br>
3.2 Used for loop to iter each of the words in the doucment using file.read().split() (this gives us the list of words in the document).<br>
3.3 For each of the words, we store them in key value pair and increment its value by 1 if it is already there in the map, create a new key for the word and make the value to 1 if key is not there.<br>
```
file = open("document", "r")
wordcount = {}
for word in file.read().split():
    if word not in wordcount:
        wordcount[word] = 1
    else:
        wordcount[word] += 1

for key, value in wordcount.items():
    print(key, value)
```