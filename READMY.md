class Student:
    def __init__(self, name, surname, gender):
        self.name = name
        self.surname = surname
        self.gender = gender
        self.finished_courses = []
        self.courses_in_progress = []
        self.grades = {}
        self.ratings_to_lectures = {}

    def rate_lecturer(self, lecturer, course, grade):
        if isinstance(lecturer, Lecturer) and course in self.courses_in_progress and course in lecturer.courses_attached:
            if 0 <= grade <= 10:
                if course in lecturer.ratings:
                    lecturer.ratings[course] += [grade]
                else:
                    lecturer.ratings[course] = [grade]

                if course in self.ratings_to_lectures:
                    self.ratings_to_lectures[course].append((lecturer, grade))
                else:
                    self.ratings_to_lectures[course] = [(lecturer, grade)]
            else:
                return 'Ошибка: оценка должна быть в диапазоне 0-10'
        else:
            return 'Ошибка'

    def average_grade_homeworks(self):
        all_grades = []
        for grades in self.grades.values():
            all_grades.extend(grades)
        if not all_grades:
            return 0
        return sum(all_grades) / len(all_grades)

    def __str__(self):
        avg = self.average_grade_homeworks()
        courses_in_progress_str = ', '.join(self.courses_in_progress)
        finished_str = ', '.join(self.finished_courses)
        return (f"Имя: {self.name}\n"
                f"Фамилия: {self.surname}\n"
                f"Средняя оценка за домашние задания: {avg:.1f}\n"
                f"Курсы в процессе изучения: {courses_in_progress_str}\n"
                f"Завершенные курсы: {finished_str}")

class Mentor:
    def __init__(self, name, surname):
        self.name = name
        self.surname = surname
        self.courses_attached = []

    def rate_hw(self, student, course, grade):
        if isinstance(student, Student) and course in self.courses_attached and course in student.courses_in_progress:
            if 0 <= grade <= 10:
                if course in student.grades:
                    student.grades[course] += [grade]
                else:
                    student.grades[course] = [grade]
            else:
                return 'Ошибка: оценка должна быть в диапазоне 0-10'
        else:
            return 'Ошибка'

    def __str__(self):
        return f"Имя: {self.name}\nФамилия: {self.surname}"

class Lecturer(Mentor):
    def __init__(self, name, surname):
        super().__init__(name, surname)
        self.ratings = {}

    def average_rating(self):
        all_ratings = []
        for grades in self.ratings.values():
            all_ratings.extend(grades)
        if not all_ratings:
            return 0
        return sum(all_ratings) / len(all_ratings)

    def __str__(self):
        avg = self.average_rating()
        return (f"Имя: {self.name}\n"
                f"Фамилия: {self.surname}\n"
                f"Средняя оценка за лекции: {avg:.1f}")

class Reviewer(Mentor):
    def __init__(self, name, surname):
        super().__init__(name, surname)

    def __str__(self):
        return f"Имя: {self.name}\nФамилия: {self.surname}"

student1 = Student('Alice', 'Smith', 'female')
student2 = Student('Bob', 'Johnson', 'male')
student3 = Student('Charlie', 'Brown', 'male')
student4 = Student('Diana', 'Adams', 'female')

lecturer1 = Lecturer('Dr.', 'Nova')
lecturer2 = Lecturer('Prof.', 'Quill')
lecturer3 = Lecturer('Mr.', 'Stone')
lecturer4 = Lecturer('Mrs.', 'Vale')

reviewer1 = Reviewer('Ann', 'Reviewer')
reviewer2 = Reviewer('Tom', 'Critic')
reviewer3 = Reviewer('Sara', 'Editor')
reviewer4 = Reviewer('Ian', 'Panel')

courses = ['Python', 'DataScience']

for st in [student1, student2, student3, student4]:
    st.courses_in_progress += courses

for lec in [lecturer1, lecturer2, lecturer3, lecturer4]:
    lec.courses_attached += courses

for rev in [reviewer1, reviewer2, reviewer3, reviewer4]:
    rev.courses_attached += courses

review_scores = {
    (reviewer1, student1, 'Python'): [9, 8],
    (reviewer2, student2, 'Python'): [7, 8, 9],
    (reviewer3, student3, 'DataScience'): [10, 9],
    (reviewer4, student4, 'DataScience'): [8, 8, 9]
}
for (rev, stu, course), grades in review_scores.items():
    for g in grades:
        rev.rate_hw(stu, course, g)

student1.rate_lecturer(lecturer1, 'Python', 9)
student1.rate_lecturer(lecturer1, 'Python', 8)
student2.rate_lecturer(lecturer2, 'Python', 7)
student3.rate_lecturer(lecturer3, 'DataScience', 10)
student4.rate_lecturer(lecturer4, 'DataScience', 9)

def average_homework_grade_by_course(students, course_name):
    """
    Возвращает среднюю оценку за домашние задания по всем студентам
    в рамках указанного курса. Если ни у кого нет оценок по курсу, вернуть 0.
    """
    all_grades = []
    for student in students:
        if course_name in student.grades:
            all_grades.extend(student.grades[course_name])
    if not all_grades:
        return 0
    return sum(all_grades) / len(all_grades)

def average_lecture_rating_by_course(lecturers, course_name):
    """
    Возвращает среднюю оценку за лекции всех лекторов в рамках указанного курса.
    Если у всех нет оценок по курсу, вернуть 0.
    """
    all_ratings = []
    for lecturer in lecturers:
        if course_name in lecturer.ratings:
            all_ratings.extend(lecturer.ratings[course_name])
    if not all_ratings:
        return 0
    return sum(all_ratings) / len(all_ratings)

students_list = [student1, student2, student3, student4]
lecturers_list = [lecturer1, lecturer2, lecturer3, lecturer4]

avg_homeworks_python = average_homework_grade_by_course(students_list, 'Python')
print(f"Средняя оценка за домашние задания по курсу Python: {avg_homeworks_python:.2f}")

avg_lectures_python = average_lecture_rating_by_course(lecturers_list, 'Python')
print(f"Средняя оценка за лекции по курсу Python: {avg_lectures_python:.2f}")

print("Lecturer info:")
print(lecturer1)
print("\nStudent info:")
print(student1)