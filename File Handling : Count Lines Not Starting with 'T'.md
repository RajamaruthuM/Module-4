# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```
with open("story.txt", "r") as file: 
    count = 0 
    for line in file: 
        if line.lstrip()[:1] != 'T': 
            count += 1 
print("Number of lines not starting with 'T':", )
```

## Output
<img width="631" height="217" alt="image" src="https://github.com/user-attachments/assets/53fa4744-3e79-4928-b849-b30ec2f0db6c" />

## Result
Thus, the Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'` is successfully completed.
