# Input files required by the program

Four file paths are given to the program as command line arguments.

1. fields.yml
2. input.csv
3. custom.txt
4. output.csv

## YAML fields file

The information related to fields is given in a YAML file.
An example of the YAML file is given below.

```yaml
# To specify weights for the clauses.
# The first element of the array is the weight for the clause specifying assignment of the field value to a particular course.
# The second element of the array is the weight for the clause specifying that there should be exactly one assignment for the current field value to a particular course.
# For program field, a course can be offered to many courses, hence only one weight for the clause specifying assignment is given.
# The weight is an integer. Negative weight indicates hard clause and positive weight indicates soft clause with the corresponding weight.
weights: # Assignment, high level
  instructor: [-1, -1]
  segment: [-1, -1]
  is_minor: [-1, -1]
  program: -1
  classroom: [-1, -1]
  slot: [-1, -1]

# To specify weights for the predefined clauses
# No  Clause                             Info
# 0   instructorSingleCourseAtATime      Instructor can have only course in a given segment and slot.
# 1   classroomSingleCourseAtATime     
# 2   programSingleCoreCourseAtATime
# 3   minorInMinorTime
# 4   exactlyOneSlotPerCourse
# 5   exactlyOneInstructorPerCourse
# 6   exactlyOneSegmentPerCourse
# 7   exactlyOneIsMinorPerCourse
# 8   exactlyOneClassroomPerCourse
# 9   coreInMorningTime
# 10  programAtMostOneOfCoreOrElective

# Here specify the predefined clause number and their corresponding weight
# The default value, if not specified is -1 (Hard clause)
predefined_weights:
  - clause: 0
    weight: -1
  - clause: 8
    weight: 10

# Specify the instructors
instructors:
  - A
  - B

# Specify the classrooms with their capacity
classrooms:
  - number: CL1
    size: 50
  - number: CL2
    size: 80

# Specify the start and end segment numbers
segments:
  start: 1
  end: 6

# Specify the possible slots in the timetable
slots:
  - name: A
    is_minor: false
    time_periods:
      - day: Monday
        start: 16:00
        end: 17:30
      - day: Wednesday
        start: 14:30
        end: 16:00
  - name: B
    is_minor: true
    time_periods:
      - day: Tuesday
        start: 10:00
        end: 11:00

# Specify all the programs
programs:
  - B.Tech.1
  - B.Tech.2
  - B.Tech.3
  - B.Tech.4
  - M.Tech.
```

## Input CSV file

The course information is given is a CSV file.
In the file, the preassigned classroom and slot can be specified.
```csv
name,class_size,instructor,segment,is_minor,B.Tech.1,B.Tech.2,B.Tech.3,B.Tech.4,M.Tech.,classroom,slot
CS101,50,A,14,No,Core,Elective,No,No,No,,
CS102,30,B,16,Yes,No,No,Elective,No,Core,CL1,A
```

## Custom constraints

The custom constraints can be specified in another file.
The grammar for custom constraint specification is given here.

## Output CSV file

The program prints the output in the CSV file in the same format as that of input.