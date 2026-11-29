# Final · The whole semester

**Week 15 · Formatting and libraries**  
**Theme:** One program that uses everything from the course  
**Type:** The final. You start it this week. You submit it in Week 16.

**Due:** Monday, December 14, 2026, at 11:59 PM Pacific Time, in the Week 16 Canvas assignment called Final. Nothing is due in Week 15 for this project.

## Demo video (required)

Paste a Google Drive or YouTube link to a short video of you running this program. Show your editor or Codespaces, scroll through your code, and run it.

Work without a working video link is incomplete.

**Your demo:** _add your link here_

## What to build

One program that uses what you learned this term. The idea is yours. It does not have to be the battle demo in `battle-demo.cpp`. I will run that file in class. You do not turn it in. You should be able to explain it: a variable, a conditional, a pointer, a reference, a struct, a `cout`, and the input.

Your program can be a report, a small menu, a quiz, or something else that fits the list below.

## Requirements

Your program has to use all of these:

- Variables, and control flow: `if`, `else`, and a loop
- Functions
- At least one array
- A pointer and a reference
- `std::string` and a struct
- `iostream`: `cout`, and `cin` or `getline`
- `iomanip`, including `setw`, so a report or table lines up
- One more library from Week 15: `fstream`, `cctype`, or `rand`

Do not use a class, a `vector`, or images. Do not add a topic we did not cover in class.

In the README, write a short explanation in your own words. Say what the program does, which tools from class it uses, and paste a run you actually got.

## Sample session

Your program will look different. This is only the shape of a short run and the kind of write-up to put in the README.

```
Name: Ada Lee
Score: 91.5
Name: Ben
Score: 78
Name: Cy
Score: 64.25

Name      Score
Ada Lee    91.5
Ben        78.0
Cy         64.2
Wrote report.txt
```

Write-up example:

```
This program reads three names and scores, prints a table that lines up, and writes the same table to a file. setw and left/right set the columns. A struct holds each row. A pointer is used to update a count. I used getline so a name can have a space.
```

## Starter

`main.cpp` is your program. It compiles as written. Put your name in the comment at the top and build from there.

`battle-demo.cpp` is the in-class example. Compile and run it so you can read it, then write your own program in `main.cpp`.

## Environment

VS 2022 · **GitHub Codespaces** · Replit · library machines

## Deliverables

1. A GitHub repo the class can open (this one, after you fork it)
2. A README with your short explanation and a run you actually got
3. A short demo video on Google Drive or YouTube (your tool, your code, and a real run)
4. Both links submitted in the Week 16 Canvas assignment called Final

## Scope

No classes or inheritance. No GUI. No `vector`. The scenario is yours, as long as the required tools are in the program.

## Integrity

- AI = tutor, not ghostwriter
- Fake ownership → zero
- Due: Monday, December 14, 2026, at 11:59 PM Pacific Time, in Week 16
- The weekly discussions stay on their usual Friday / Sunday schedule. They are not part of this Canvas submission.
- Late: course policy (−10%/day unless stated otherwise)

## Rubric (100)

| Criterion | Pts |
|-----------|----:|
| Code submitted that does the work | 50 |
| Video explanation | 50 |

## Getting started

1. Fork this repo on GitHub.
2. Clone your fork.
3. Compile and run your starter, then the demo:

```bash
g++ -std=c++17 -Wall -Wextra -o final main.cpp && ./final
g++ -std=c++17 -Wall -Wextra -o battle-demo battle-demo.cpp && ./battle-demo
```

On Windows (Visual Studio), open the `.cpp` file and use **Local Windows Debugger**.

4. Write your program in `main.cpp`. Keep `battle-demo.cpp` as the example.
5. Record a short demo that shows your tool, your code, and a real run. Host it on Google Drive or YouTube, and paste the link in the **Demo video** section above.
6. In Week 16, submit your repo URL and your video link on the Canvas assignment called Final.
