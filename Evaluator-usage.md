# How to Evaluator

Creating a new Evaluator instance:

`Evaluator evaluator = new ExampleEvaluator();`

By default evaluator-constructors don't expect parameters.

_To see how to evaluate a generation, see the GeneticTrainer how-to._

There will be more than one Evaluator-Kind (classes), so add a dropdown or similar to the GUI, to choose which to use (needed to optimize the evaluator, which is very important).

There may be methods added to get info about the learning-curve, which would be a good way to optimize the trainer-configs while the training process by hand (easier than by computer). Take this into account and maybe prepare for GUI functions.