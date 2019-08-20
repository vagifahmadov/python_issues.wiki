Welcome to the python_issues wiki!

`student_list = []
condition = True
first = False
while condition:
    if first:
        continue_process = input("Continue? (yes/no): ")
    else:
        continue_process = "yes"
    if continue_process.lower() == "no":
        condition = False
        break
    name = input("Insert name: ")
    age = int(input("Insert age: "))
    card_number = int(input("Insert card id: "))
    dict_student = {
        "firstName": name,
        "ageStudent": age,
        "cardId": card_number
    }
    student_list.append(dict_student)
    first = True

print("-------------------------------------------")
for student in student_list:
    print(student["firstName"], '  |', student["ageStudent"], '  |  ', student["cardId"])
print("-------------------------------------------")`