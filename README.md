# SE-Task_7

Stage-wise Implementation
We'll write 4 versions:
1.	Hard-coded values
2.	Keyboard input
3.	Read from file (one set of inputs)
4.	Read from file (multiple sets of inputs)
We'll use Python for all versions.

The Waterfall model is linear and sequential. Each phase is completed fully before the next one begins.
Phases:
1.	Requirement Analysis
o	Decide: what inputs? (a, b, c, time)
o	Output: Temperature
2.	System Design
o	Design UI, function T(t) = at² + bt + c
3.	Implementation
o	Write Python code
4.	Testing
o	Test with different coefficients
o	Check boundary values (e.g., t = 0, t = 24)
5.	Deployment
o	Run on systems, collect feedback
6.	Maintenance
o	Fix bugs, improve usability

Iterative Model
In the Iterative model, you develop the system in small parts (iterations), gradually improving with each version.
Phases per Iteration:
Iteration	Features Added
1	Input/output with fixed a, b, c values
2	Allow user input for coefficients
3	Add file input/output
4	Build a simple UI
5	Error handling and validations

•	In Agile, the team works in short sprints (1–2 weeks) with collaboration, daily standups, and continuous feedback.
Sprint Planning:
Sprint	Tasks
1	Set up repo, basic input/output
2	Accept user input for coefficients and time
3	Add file input/output, unit tests
4	Build simple GUI or CLI
5	Final testing, documentation, deployment


