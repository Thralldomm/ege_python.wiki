**import itertools**

There are two main methods in itertools
* **product** - all combinations
* **permutation** - all combinations, but no repeats

#### Plan:
1. Create an alphabet (a string, from which the combinations will be formed)
2. Choose either _product_ or _permutations_ method depending on the task
3. Store the result of the function in a list (dont forget to convert types)
4. Alter the list according to your task


## Product

* Сколько слов длины 5, начинающихся с гласной буквы, можно составить из букв Е, Г, Э? Каждая буква может входить в слово несколько раз. Слова не обязательно должны быть осмысленными словами русского языка.

```
import itertools
alphabet = "ЕГЭ" # весь алфавит
vol = "ЕЭ" # гласные
ar = itertools.product(alphabet, repeat = 5) #Размещение с повторением (5 - длина слова)
# егэээ егээе егээг егэеэ егэег ...

count = 0 # счетчик
for e in list(ar): # проходимся по списку
    if e[0] in vol: # если первая буква элемента списка - гласная, то так уж и быть - считаем
            count += 1
print(count)
```


* Сколько слов длины 5, начинающихся с согласной буквы и заканчивающихся гласной буквой, можно составить из букв З, И, М, А? Каждая буква может входить в слово несколько раз. Слова не обязательно должны быть осмысленными словами русского языка.

```
import itertools

alph = "ЗИМА"
sog = "ЗМ"
gl = "ИА"

all = itertools.product(alph, repeat=5)

count = 0

for i in list(all):
    if i[0] in sog and i[4] in gl:
        count+=1

print(count)
```


* Вася составляет 5-буквенные слова, в которых есть только буквы С, Л, О, Н, причём буква С используется в каждом слове ровно 1 раз. Каждая из других допустимых букв может встречаться в слове любое количество раз или не встречаться совсем. Словом считается любая допустимая последовательность букв, не обязательно осмысленная. Сколько существует таких слов, которые может написать Вася?

```
import itertools

alph = "СЛОН"

all = itertools.product(alph, repeat=5)

count = 0

for i in list(all):
    if i.count("С") ==1:
        count+=1

print(count)
```



* Ольга составляет таблицу кодовых слов для передачи сообщений, каждому сообщению соответствует своё кодовое слово. В качестве кодовых слов Ольга использует 4-буквенные слова, в которых есть только буквы A, B, C, D, X, Y, Z. При этом первая буква кодового слова  — это буква X, Y или Z, а далее в кодовом слове буквы X, Y и Z не встречаются. Сколько различных кодовых слов может использовать Ольга?

```
import itertools 
import re
 
alph = "A, B, C, D, X, Y, Z"
print(re.sub('\W+','', alph )) # удаляет все спец символы, пунктуацию, пробелы

a = "XYZ"
sp = list(itertools.product(re.sub('\W+','', alph ), repeat=4))

sum = 0
for s in sp:
    if s[0] in a and (s[1] not in a and s[2] not in a and s[3] not in a):
        sum+=1

print(sum)
```


- Альтернативное решение:

```
s = 0
for a in "XYZ":
    for b in "ABCD":
        for c in "ABCD":
            for d in "ABCD":
                s +=1

print(s)
```


***


## Permutations
* Герасим составляет 7-буквенные коды из букв Г, Е, Р, А, С, И, М. Каждую букву нужно использовать ровно 1 раз, при этом нельзя ставить подряд две гласные или две согласные. Сколько различных кодов может составить Герасим?

```
import itertools 
alph = "ГЕРАСИМ"
gl = "ЕАИ"
sogl = "ГРСМ"

sp = list(itertools.permutations(alph)) # перестановка (то есть никаких повторений )

sum = 0
for a in sp:
    flag = True          
    for i in range(len(a)-1):              
        if (a[i] in sogl and a[i+1] in sogl) or (a[i] in gl and a[i+1] in gl) :
            flag = False   
            
    if flag==True:         
        print(a)
        sum+=1

print(sum)

```



* Ольга составляет 5-буквенные коды из букв О, Л, Ь, Г, А. Каждую букву нужно использовать ровно 1 раз, при этом Ь нельзя ставить первым и нельзя ставить после гласной. Сколько различных кодов может составить Ольга?



```
import itertools 
alph = "ОЛЬГА"
gl = "ОА" 

sp = list(itertools.permutations(alph)) # перестановка (то есть никаких повторений )

sum = 0
for a in sp:
    flag = True 
    i = 0
    while i<=3:
        if a[0]=="Ь" or (a[i] in gl and a[i+1]=="Ь"): 
            flag = False
        i+=1
    if flag==True:
        sum+=1 
              
print(sum)

```
