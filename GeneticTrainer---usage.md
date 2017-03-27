# How to GeneticTrainer

To train with the GeneticTrainer, you need a few prerequisites. 
- You need to know how many planets the optimized system is supposed to have.
- You need to know how many arguments each planet has.
- Then you need to decide a size of each generation (how many phenotypes will be created / how many simulations will be executed each generation). The more the better for the learning process, but it may obviously be heavy on calculations, and a huge amount does not help if no generations can be processed.

Then you can already create your GeneticTrainer instance, using the constructor! :D 

`GeneticTrainer trainer = new GeneticTrainer(int numPlanets, int paramsPerPlanet, int genomesPerGeneration);`

_At this point it would be clever to decide on an Evaluator - see the corresponding how-to for that. Note that it is possible to use different evaluators between each generation. It might not be clever though, as the regularity of one evaluator ensures a constant optimization towards one goal. But you might find it helpful to have some evaluators to optimize specific aspects for more controlled development._

To start of, you need to create the first generation of genomes, which will be randomly generated:

`trainer.generateFirstGeneration();`

Now we have generated a generation. But this is only the numbers to start with. There's no simulation executed or created yet. To create the generations, simply call:

`trainer.startSimulations();`

The simulations are now created, but nothing has been calculated yet. The next interesting part is updating all simulations once (meaning calculating the next situation for all the simulations):

`trainer.step();`

Now it might already be that all simulations have ended, or not. To find out there's a method:

`trainer.isRunningSimulations()`

It returns `false` if they all have finished, meaning you can end executing steps. It returns `true` if there are still some simulations left. _It might be clever to stop making steps after a set period of steps to ensure that all simulations end at some point. If there has been the ideal find, the simulation would never end... Which could create Problems or be simply annoying._

Now that the simulations are done executing, we can evaluate the generation. To do so, we pass the result of `trainer.getEvalEvents()` into out the evaluator from earlier (and ideally save the results):

`float[] results = evaluator.eval(trainer.getEvalEvents());`

Now that the generation has been created, executed and evaluated, we can create the next generation based on the data, by passing the result of the evaluation and the evaluator-type into this function:

`trainer.generateNextGeneration(results, evaluator.isCostFunction());`

Now you have a new generation, just like it was after the call to `trainer.generateFirstGeneration()`. So you can start the process from there again, for as long as you want. The longer, the more training.

## Additional info
There's things to configure, which can be called between different parts of the execution process above, or before, which will be explained now.

There are also some methods to get info to show on screen, as the above only runs in the background and doesn't give any info as to what to render. This has the advantage that it can be decided to only render every second step, essentially creating a time-lapse.

### Keep the best genome

The trainer has the option to keep the best performing generation and simply copy it for the next generation, to ensure that no performance-loss is possible. While this generally sounds like a good idea, if the phenotype-amount per generation is very small it is generally better to not do this, if the mutational chances are low as well, to ensure diversity and change over generations. But once the amount is higher, this should generally be enabled.

- `keepsBest()` **boolean** Whether this option is enabled. Defaults to false.
- `enableKeepBest()` **void** Enables this option.
- `disableKeepBest()` **void** Disables this option.
- `toggleKeepBest()` **void** Toggles this option. Meaning a true becomes a false and a false becomes a true.
- `setKeepBest(boolean)` **void** Sets this option to whatever state passed as parameter.

### Configuring mutation-chances

Before generating a new generation, you have the possibility to change the chance of the genomes mutating at any time you want. This is supported to allow a higher mutational-chance if the learning curve seems to have found a maximum, which might be local. To set the two parameters that define mutational chances, use the functions:

- `setChanceOfMutation(float)`
- `setChanceOfCompleteMutation(float)`

The first just sets the chance for a genome to mutate at all. The default value is 3% (or .03F). The second sets the chance that a genome that was selected for mutation changes to a completely random value instead of just changing the current value slightly in any direction. The default value is 4% (or .04F). It generally is a good idea to keep the best genome for the next generation if these chances are relatively high. It might be a bad idea if the phenotype-count is relatively small for each generation and the chances of mutation as well, to ensure enough diversity and change from generation to generation.

The setters have accordingly-named getters.

### Learning Curves

Learning curves or learning graphs show the performance over time. This enables manually evaluating the current progress and changing parameters accordingly.

The user can configure learning curves completely on their own, but there will be some helper-functions to make this easier and faster.

The GeneticTrainer has a few methods to calculate and remember learning history and thereby generating values for learning-graphs:

- `getLearningGraphHeight()` **float** The maximum height the graph can reach. This exists for calculatory purposes. Defaults to 100.
- `configureLearningGraphHeight(float)` **void** Sets the maximum height the graph can reach. Be careful: changing this after already having added points to the graph might mess it up! Defaults to 100 and does not need to be changed.
- `addLearningGraphPoints(float[] points, float maxValue, boolean byCostFunction)` **void** This method adds points to the graphs. The values for this can be extruded from the evaluator, using the `eval(...)`, `maxValue()` and `isCostFunction()` methods. Note: you might want to save the result of `eval(...)` to a variable, because you might want to change it before giving it to this method, and you likely will want to pass it to `generateNextGeneration(...)`. To not have a graph for every genome, use the LearningCurveHelper-class to get some basic examples of values extruded, like maximum, minimum or average.
- `getLearningGraphs()` **ArrayList<float[]>** This method returns the values for all the points. The index in the ArrayList determines the x-Coord, the index in the float[] determines which graph the point belongs to and the value of the float[] determines the y-Coord.
- `getLearningCurveNames()` **String[]** Returns an array of names that can be used to display the graphs with the names. Defaults to `{ "Top", "Avg", "Low" }`.
- `setLearningCurveNames(String[])` **void** This method sets the names that can be accessed with the method above.