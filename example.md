```
# generate random integer values
import random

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



kupon = [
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
  ham_kupon([40, 30, 30]),
  ham_kupon([40, 30, 30]),
]

for item in kupon:
  print (item)
```

```
predictions = [
  [40,30,60],
  [40,30,60],
  [40,30,60],
  [40,30,60],
  [40,30,60],
  [40,30,60],
  [40,30,60],
  [40,30,60],
  [40,30,60],
  [40,30,60],
  [40,30,60],
  [40,30,60],
  [40,30,60]
]
  
```