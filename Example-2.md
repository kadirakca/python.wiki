```
import random # generate random integer values
import os

def ham_kupon(input):
  # generate random integer values
  random_number = random.randint(0,100)
  # print ("Random number %s" % random_number)
  if random_number >= 0 and random_number <= input[0]:
    return 1
  elif random_number > input[0] and random_number <= (input[0] + input[1]):
    return 0
  elif random_number > input[1] and random_number <= (input[0] + input[1] + input[2]):
    return 2
  else:
    print ("Error")


# method2 generatepredicitions
kupon = [
  ham_kupon([50, 30, 20]),
  ham_kupon([30, 60, 10]),
  ham_kupon([40, 30, 30]),
  ham_kupon([40, 30, 30]),
  ham_kupon([40, 30, 30]),
  ham_kupon([40, 30, 30]),
  ham_kupon([40, 30, 30]),
  ham_kupon([40, 30, 30]),
  ham_kupon([40, 30, 30]),
  ham_kupon([40, 30, 30]),
  ham_kupon([40, 30, 30]),
  ham_kupon([40, 30, 30]),
  ham_kupon([40, 30, 30]),
  ham_kupon([40, 30, 30]),
  ham_kupon([40, 30, 30]),
]

#method 3

random_numbers = []
for item in kupon:
  random_numbers.append(item)
print(random_numbers)

#   method 4

input = [
  [40, 30, 30],
  [50,30,20],
  [40, 30, 30],
  [50,30,20],
  [40, 30, 30],
  [50,30,20],
  [40, 30, 30],
  [50,30,20],
  [40, 30, 30],
  [50,30,20],
  [40, 30, 30],
  [50,30,20],
  [40, 30, 30],
  [50,30,20],
  [40, 30, 30]
]






def multiply(input, random_numbers):
  multiply = 1
  for i, number in enumerate(random_numbers, start=0):
    print("Match {}: {}".format(i, number))
    if number == 1:
      print(input[i][0])
      multiply *= input[i][0]
    elif number == 0:
      print(input[i][0])
      multiply *= input[i][1]
    elif number == 2:
      print(input[i][0])
      multiply *= input[i][2]
  return multiply

big_number = multiply(input, random_numbers)

print("big_number")
print(big_number)

power = big_number/(1000000000000000000000000000000)
print(power)



# another method

if power >= 4e-08 and power <= 40e-08:
  print("ok")
  print(power)
else:
  print("not")
  print("Restarting...")
  os.system("python script_v1.py")
  exit()
```