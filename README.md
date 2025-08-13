# friends_missions
import random
answer = random.randint(1,100)
count = int(0)

while True:
 player = int(input())
 if player == answer:
    count = count + 1
    print(answer,"正解！",count)
    break

 elif player > answer:
      print("数値が大きいです！")
      count = count + 1
  
 
 elif player < answer:
      print("数値が小さいです！")
      count = count + 1
