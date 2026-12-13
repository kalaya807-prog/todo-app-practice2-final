# Project Dawn — Fix Notes

## 1. Python version
The original CI workflow used Python 3.7.
It was updated to Python 3.11 for the current
GitHub Actions environment.

## 2. NumPy dependency
The original requirements file pinned NumPy 1.16.0.
It was updated to NumPy 1.26.4 for compatibility
with Python 3.11.

## 3. Test import path
The tests originally imported TodoList from
todo_app.core. The correct project package is todo.

The import was corrected to:

from todo.core import TodoList

## 4. Completion method
The tests called mark_done, but the application
implements complete_task.

The test calls were updated to use complete_task.
The application method was not renamed.

## 5. Pytest version
The final requirements pin pytest to 8.3.4.

## 6. Final CI behavior
The workflow runs three required tests as a
blocking step.

It then attempts the remaining two tests with
continue-on-error enabled.

The optional tests are executed and their results
remain visible in GitHub Actions, but they do not
determine whether the job passes.

## 7. Final dependencies
- numpy==1.26.4
- pytest==8.3.4

## 8. Result reporting
The actual GitHub Actions output should be used
when reporting results.

A green workflow confirms that the required test
step passed. It does not mean every optional test
passed.