# Group assignment 2.5: Waterschap 'dam

<Assignment introduction>

You can preview the instructions of this assignment on https://mude.citg.tudelft.nl/workbook-2026/assignments/GA2.5/README.html. After the deadline, this link will include solutions. The preview without solutions will remain available here: https://mude.citg.tudelft.nl/workbook-2026/no_solutions/assignments/GA2.5/README.html. All files of an assignment can be downloaded as [`.zip`-file](https://mude.citg.tudelft.nl/workbook-2026/_custom_downloads/assignments/GA2.5/all_files_GA_2_5.zip) to your computer.

At 11:30, you'll have to close laptops and receive a set of questions to be solved as a group. These questions are based on what you did in the first three hours. You can make use of notes written in the first three hours, but you are not allowed to use any other resources like AI. At 12:30, you'll hand in your handwritten answers to the questions.

Before you can start this assignment, you should have read the theory in the [book](https://mude.citg.tudelft.nl/book/2026/optimization/overview.html), completed the [Wednesday's workshop](https://mude.citg.tudelft.nl/workbook-2026/assignments/WS2.5/README.html) and the [programming assignment](https://mude.citg.tudelft.nl/workbook-2026/assignments/PA2.5/README.html) of this week.

In this assignment you’ll make exercises on the following topics:

- [Mixed Integer Linear Programming](./Analysis_MILP.ipynb)
  - In this assignment you will implement a **Mixed-Integer Linear Programming** model in **Pyomo + HiGHS** for the Amsterdam HoReCa waterborne logistics network design problem. You will:
    * Implement the MILP model presented in the book chapter
    * Explore how the solution changes when emission penalties are varied (via $\lambda$)
- [Genetic Algorithm](./Analysis_GA.ipynb)
    - In this notebook, we illustrate how a metaheuristic approach, specifically a genetic algorithm (GA), can be used to obtain high-quality (though not guaranteed optimal) solutions more efficiently.

        We showed in the previous notebook how to use MILP to solve the Waterborne Urban Logistics Problem in Amsterdam.  As you observed, computation times increase rapidly as the problem grows in scale. 

> By Nadia Pourmohammadzia and Gonçalo Homen de Almeida Coreia , Delft University of Technology. CC BY 4.0, more info [on the Credits page of Workbook](https://mude.citg.tudelft.nl/workbook-2026/credits.html).
