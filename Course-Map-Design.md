## Minutes: tutoring candidate meeting (2018-10-26)

### Symptoms
- Repeat Piazza questions
- Lack of course demand (esp. EE)

### Issues
- Integrate CS / EE maps
- Tracks (general / specialized)
- Clustering in chart affects student clustering
- ++course survey data (student sentiment beyond prof / ta ratings)
- Missing info on map
  - Prerequisites
    - Hard prerequisites (content dependency)
    - Soft prerequisites (helpful background)
  - Future
    - Research labs
    - Grad-level classes
    - Careers
  - Course load
    - Projects v. pset
    - Application v. theory
- Incomplete areas
  - EE (in general)
  - 160 (HCI)
  - 169 (software engineering)
  - 180 (+ 126 / 127)
  - 194-x (commonly-taught ones, like 194-26)
- Plans for specific fields

## Minutes: tutoring meeting (2018-10-26)
See: course map wip in slack

Design: tiered structure for courses
```
core courses: 61a/b/c, 16a/b
              |
-------------------------------
ai/ml signals theory systems ...
core classes layer
^       ^       ^       ^
|       |       |       |
extension classes layer
^       ^       ^       ^
|       |       |       |
specialized classes layer
^       ^       ^       ^
|       |       |       |
grad classes layer
```

Rough model implementation
```py
class Course(models.Model):
    name = CharField()                 # char, not int, because of alpha suffixes like 16a / 61a
    type = ForeignKey(CourseType)      # primary course type (ai/ml, systems, signals, etc), for primary color / position
    related_types = ManyToManyField(CourseType)  # secondary course types, for related fields
    level = IntegerField()             # 0 = lower div core, 1 = topic core, 
    prereqs = ManyToManyField(Course)  # pointers to many (0+) prereqs
    related = ManyToManyField(Course)  # pointers to many related courses

class CourseType(models.Model):
    name = CharField()
```

The level field (an integer) should be convertible to a long and short text form:
- 0 => Core / -
- 1 => Field Core / Core
- 2 => Extension / Ext
- 3 => Specialty / Spec 
- 4 => Graduate / Grad

Building the graph is somewhat simplified by the tiered level structure / type grouping: we arrange courses by level / type, then connect the prerequisite links.