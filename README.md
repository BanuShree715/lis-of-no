# lis-of-no
numbers = []
num = int(input('How many numbers: '))
for n in range(num):
    x = int(input('Enter number '))
    numbers.append(x)
print("Sum of numbers in the given list is :", sum(numbers))

output
How many numbers: 3
Enter number 13
Enter number 15
Enter number 17
Sum of numbers in the given list is : 45
