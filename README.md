# Find-the-Sum-of-First-N-Even-Numbers
n = int(input("Enter the Limit : "))
s = 0

for i in range(0, n + 1, 2):
    s = s + i

print("The sum is :", s)
Output;
The sum is : 30
