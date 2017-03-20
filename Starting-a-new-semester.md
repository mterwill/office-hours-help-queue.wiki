At the start of a new semester, the eecs.help maintainer should archive old courses in order to reset the statistics page while preserving data from past semesters.

There is a [rake task](https://github.com/mterwill/classroom-help-queue/blob/master/lib/tasks/archive_courses.rake) available to help with this. The task:

- Duplicates all courses, instructors, and queues.
- Sets a boolean `archived` field on the old courses and renames them to a semester input upon invoking the script.

To invoke, on the eecs.help server in the rails root directory run:

```bash
$ bundle exec rake archive_courses
```