# Switching diffusion of a membrane molecule

Draft notebook for the Stochastic Processes and Simulations in Natural Sciences group project.

[Open the notebook](switching_diffusion_project.ipynb). It simulates a molecule moving on a membrane with a fast free state and a slow bound state. We vary how long the states persist while keeping their long-run proportions fixed, then use a two-state filter to predict the next displacement. All paths are generated in the notebook; no experimental data are used.

To run it locally, install `numpy`, `pandas` and `matplotlib`, open the notebook in Jupyter or VS Code, and run all cells from the top. The random seed is 42.

Before submission, add both group members' names in the first cell. Each member should check the figures and be able to explain the simulation update, the stationary state proportions and the filtering step for the individual oral exam.
