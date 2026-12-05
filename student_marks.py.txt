
# Student Marks Calculator

# Get marks from the user
maths = int(input("Enter Mathematics marks: "))
python = int(input("Enter Python marks: "))
chemistry = int(input("Enter Chemistry marks: "))

# Calculate total marks
total = maths + python + chemistry

# Calculate average marks
average = total / 3

# Assign grade
if average >= 80:
    grade = "A"
elif average >= 60:
    grade = "B"
else:
    grade = "C"

# Display results
print("\n----- STUDENT RESULT -----")
print("Total Marks:", total)
print("Average Marks:", round(average, 2))
print("Grade:", grade)
