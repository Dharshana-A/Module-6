# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

## 🧠 ALGORITHM

1. **Create Class `A`**:
   - Define the `__init__()` method to initialize the object with a value `a`.

2. **Overload the `<` Operator**:
   - Define the `__lt__()` method with logic:
     - If `self.a < o.a`, return `"ob1 is less than ob2"`
     - Else, return `"ob2 is less than ob1"`

3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.

4. **Use `<` Operator**:
   - Use `print(ob1 < ob2)` to trigger the overloaded behavior.

---

## 💻 Program
```python
class A:
    def __init__(self, a):
        self.a = a

    def __lt__(self, o):
        if self.a < o.a:
            return "ob1 is less than ob2"
        else:
            return "ob2 is less than ob1"


ob1 = A(10)
ob2 = A(20)

print(ob1 < ob2)
```
## Output
<img width="242" height="40" alt="596701611-4ec98676-4ddc-4d54-84ff-3b6c2ef73da4" src="https://github.com/user-attachments/assets/ba834b59-82af-4075-8fb5-13f4f3a41e6b" />

## Result
Thus, the Python program to demonstrate operator overloading by overloading the less than (<) operator using a custom class was executed successfully and the output was verified.
