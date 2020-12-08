```
import random # generate random integer values
import os

#   method 4
input = [
  [100, 0, 0],
  [0,100,0],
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

#   method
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


#   method2 generate predicitions
kupon = [
  ham_kupon([100, 0, 0]),
  ham_kupon([30, 60, 10]),
  ham_kupon([0, 100, 0]),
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

#   method 3
random_numbers = []
for item in kupon:
  random_numbers.append(item)


#   method
def multiply(input, random_numbers):
  multiply = 1
  for i, number in enumerate(random_numbers, start=0):
    if number == 1:
      # print(input[i][0])
      multiply *= input[i][0]
    elif number == 0:
      # print(input[i][0])
      multiply *= input[i][1]
    elif number == 2:
      # print(input[i][0])
      multiply *= input[i][2]
  return multiply

big_number = multiply(input, random_numbers)
power = big_number/(1000000000000000000000000000000)

#   another method
if power >= 4e-08 and power <= 40e-08:
  print(random_numbers)
  print("power: " + str(power))
  print("big number: " + str(big_number))
  print("ok: " + str(power) + "\n")
else:
    print("not ok restarting...")
    os.system("python script_v1.py")
    exit()
```