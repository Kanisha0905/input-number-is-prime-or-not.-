# input-number-is-prime-or-not.-
number = int(input("Enter any number: "))

# prime numbers are greater than 1
if number > 1:
    for i in range(2, number):
        if number % i == 0:
            print(number, "is not a prime number")
            break
    else:
        print(number, "is a prime number")
else:
    print(number, "is not a prime number")


Enter any number: 3
3 is a prime number
