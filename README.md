# Day-3-Internship

1.*Remove duplicates from a list*

a={10,20,30,40,10,50}
print(a)

O/P:
{50, 20, 40, 10, 30}

2.*Count the unique words in a sentence*

a="I like Chocolate"
words=a.split()
unique=set(words)
print(len(unique))

O/P:
3

3.*Find the common elements of two lists*

a={10,20,30,40,50}
b={30,40,50,60,70}
print(a&b)

O/P:
{40, 50, 30}

4.*Find the vowels present in a string*

a = input()
vowels = "aeiou"

for i in a:
    if i in vowels:
        print(i)

O/P
Nithya Sree
i
a
e
e

5.*Check whether all characters in a string are unique*

s = input()
if len(s) == len(set(s)):
    print("All characters are unique")
else:
    print("Duplicate characters found")

O/P:
10 20 10 25 30 
Duplicate characters found

6*Find the missing number in a list from 1 to n*

a = set(map(int, input().split()))
b = len(a) + 1
for i in range(1, b+1):
    if i not in a:
        print(i)
O/P:
1 2 4 5
3

7*Find the first repeated element in a list.*

a = list(map(int, input().split()))
s = set()
for i in a:
    if i in s:
        print(i)
        break
    s.add(i)

  O/P
  10 20 10 30
  10

*8.Check whether a string is a pangram*

a = input().lower()
s = set(a)
if len(s.intersection("abcdefghijklmnopqrstuvwxyz")) == 26:
    print("Pangram")
else:
    print("Not Pangram")

    O/P:
    jai shriram engineering college
    Not Pangram

*9.All set methods*

a = {10, 20, 30, 40}
b = {30, 40, 50, 60}
print(a.union(b))
print(a.intersection(b))
print(a.difference(b))
print(a.symmetric_difference(b))

a.add(70)
print(a)

b.add(80,90)
print(b)

a.remove(20)
print(a)

a.copy()
print(a)

b.pop()
print(b)

print(a.issubset(b))
print(b.issuperset(a))

a.discard(100)
print(a)

a.clear()
print(a)
 
print(len(a))

print(a.isdisjoint(b))

O/P
{40, 10, 50, 20, 60, 30}
{40, 30}
{10, 20}
{10, 50, 20, 60}
{70, 40, 10, 20, 30}
{40, 80, 50, 90, 60, 30}
{40, 10, 30}
{50, 60, 30}
False
False
{40, 10, 30}
set()
0
True
