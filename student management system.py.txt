students = {}
def add_student():
    student_id = input("enter student id ")
    for student in students:
        if student["id"]==student_id:
            print("That id already exists.")
            return
    name=input("enter student name: ")
    age=int(input("enter student age: "))
    course=input("enter course: ")
    marks=float(input("Enter marks: "))
    new_student={
        "id":student_id,
        "name":name,
        "age":age,
        "course":course,
        "marks":marks
}
    students.append(new_student)
    print("Student added.")
 def view_students():
    if len(students)==0:
        print("there are no students")
    else:
        for student in students:
            print(
                "ID:",student["id"],
                "Name:",student["name"],
                "Age:",student["age"],
                "Course:",student["course"],
                "Marks:",student["marks"]
)
def search_student():
    student_id = input("enter the student id to search for: ")
    for student in students:
        if student["id"]==student_id:
            print("Name:",student["name"])
            print("Age:",student["age"])
            print("Course:",student["course"])
            print("Marks:",student["marks"])
            return
    print("student not found.")
def update_student():
    student_id=input("enter the student id to update: ")
    for student in students:
        if student["id"]==student_id:
            student["name"]=input("enter the new name: ")
            student["age"]=int(input("enter the new age: "))
            student["course"]=input("enter the new course: ")
            student["marks"]=float(input("enter the new marks: "))
            print("student updated.")
            return
    print("student not found.")
def delete_student():
    student_id=input("enter the student id to delete: ")
    for student in students:
        if student["id"]==student_id:
            students.remove(student)
            print("student deleted.")
            return
    print("student not found.")
while True:
    print("\nstudent management system")
    print("1. add student")
    print("2. view students")
     print("3. search for a student")
      print("4. update a student")
    print("5. delete a student")
    print("0. exit")
    choice=input("enter your choice: ")
    if choice=="1":
        add_student()
    elif choice=="2":
        view_students()
    elif choice=="3":
        search_student()
    elif choice=="4":
        update_student()
    elif choice=="5":
        delete_student()
      elif choice=="0":
        print("thanku for using this system")
        break
    else:
        print("invalid, try again")